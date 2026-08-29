<html>

<body>
    <!--StartFragment-->
    <html>

    <head></head>

    <body>
        <h1>NimbusKV Wiki</h1>
        <p><strong>Reactive, TTL-aware, optimistic-concurrency key/value store for Python.</strong></p>
        <p><img src="https://img.shields.io/badge/version-3.0.1-blue" alt="version"> <img
                src="https://img.shields.io/badge/python-3.9%2B-blue" alt="python"> <img
                src="https://img.shields.io/badge/license-GPL--3.0-lightgrey" alt="license"> <img
                src="https://img.shields.io/badge/tests-36%20passing-brightgreen" alt="tests"></p>
        <blockquote>
            <p>This wiki tracks the <code>latest</code> branch (currently <strong>v3.0.1</strong>). For the original
                v3.0.0 architecture writeup, see <a
                    href="https://github.com/hemanshu03/NimbusKV/blob/v3.0.0-release/docs/v3.0.0.md"><code>v3.0.0</code></a>.
            </p>
        </blockquote>
        <h2>Table of contents</h2>
        <ol>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#1-overview-1">Overview</a></li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#2-whats-new-in-v301">What's new in v3.0.1</a></li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#3-install">Install</a></li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#4-quick-start">Quick start</a></li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#5-core-api">Core API</a></li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#6-ttl">TTL</a></li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#7-reactive-subscriptions">Reactive
                    subscriptions</a></li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#8-atomic-compound-updates">Atomic compound
                    updates</a></li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#9-batch-operations">Batch operations</a></li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#10-wait_for--thread-coordination-without-polling"><code>wait_for</code>
                    — thread coordination</a></li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#11-async">Async</a></li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#12-persistence-backends">Persistence backends</a>
            </li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#13-architecture">Architecture</a></li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#14-testing-and-ci">Testing &amp; CI</a></li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#15-whats-explicitly-not-in-this-version">What's
                    explicitly not in this version</a></li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#16-license">License</a></li>
            <li><a href="https://github.com/hemanshu03/NimbusKV/wiki#17-contributing">Contributing</a></li>
        </ol>
        <hr>
        <h2>1. Overview</h2>
        <p>NimbusKV is a lock-free-reads, optimistic-concurrency key/value store built around one idea: <strong>the
                store is an immutable snapshot, and every write is "build a new snapshot, try to swap it in, retry if
                you lost the race."</strong></p>
        <pre><code class="language-mermaid">flowchart LR
subgraph Callers
R1[Reader thread]
R2[Reader thread]
W1[Writer thread]
W2[Writer thread]
end

R1 -- "get() / keys() / items()" --&gt; SNAP[Current Snapshot\nimmutable]
R2 -- "get() / keys() / items()" --&gt; SNAP

W1 -- "1. build new snapshot" --&gt; NEW1[Candidate Snapshot A]
W2 -- "1. build new snapshot" --&gt; NEW2[Candidate Snapshot B]
NEW1 -- "2. CAS swap" --&gt; SNAP
NEW2 -- "2. CAS swap (loses race → retries)" --&gt; NEW1

SNAP -.write-through mirror.-&gt; PB[(Persistence Backend)]
</code></pre>
        <p>Key properties:</p>

        Property | Behavior
        -- | --
        Reads | Never block — always read the current immutable snapshot
        Writes | Never lock the whole store — build → swap → retry on conflict
        Concurrency model | Optimistic concurrency / STM-style, not "dict behind a mutex"
        Runtime | One codebase, auto-adapts to GIL vs free-threaded Python
        Reactivity | subscribe() push, wait_for() blocking-without-polling
        TTL | Built-in expiry with its own 'expire' event
        Persistence | Optional write-through mirror (memory / SQLite / Redis); never on the read path


        <p>If the backend already has data, it's loaded into memory before the constructor returns (already-expired keys
            are skipped during rehydration).</p>
        <h3><code>set(key, value, ttl=None)</code></h3>
        <pre><code class="language-python">ld.set('foo', 123)
ld.set('session:abc', {'user': 'alvin'}, ttl=3600)  # expires in 1 hour
</code></pre>
        <p>Setting a key with no <code>ttl</code> cancels any previously pending expiry on that key.</p>
        <h3><code>get(key, default=None)</code></h3>
        <pre><code class="language-python">ld.get('foo')             # 123
ld.get('missing', 'n/a')  # 'n/a'
</code></pre>
        <p>Always reads from memory — never touches the persistence backend, so this is fast regardless of backend.</p>
        <h3><code>delete(key) -&gt; bool</code></h3>
        <pre><code class="language-python">ld.delete('foo')  # True if it existed, False if already gone
</code></pre>
        <p>Also cancels any pending TTL for that key, so a manual delete can't race with a later automatic expiry.</p>
        <h3><code>exists(key) -&gt; bool</code>, <code>key in ld</code></h3>
        <pre><code class="language-python">ld.exists('foo')
'foo' in ld
</code></pre>
        <h3><code>keys()</code>, <code>items()</code>, <code>len(ld)</code>, iteration</h3>
        <pre><code class="language-python">ld.keys()     # point-in-time list of keys
ld.items()    # point-in-time list of (key, value) pairs
len(ld)
for k in ld: ...
</code></pre>
        <p>Snapshot-safe: the list you get back won't change under you even while writers are actively modifying the
            store.</p>
        <h3><code>repr(ld)</code></h3>
        <pre><code class="language-python">&gt;&gt;&gt; ld
&lt;NimbusKV size=3 backend=NullBackend&gt;
</code></pre>
        <hr>
        <h2>6. TTL</h2>
        <pre><code class="language-python">ld.set('temp', 'value', ttl=5)  # expires in 5 seconds
</code></pre>
        <pre><code class="language-mermaid">stateDiagram-v2
[*] --&gt; Live: set(key, value, ttl=N)
Live --&gt; Live: set(key, new_value, ttl=M)\n(old deadline invalidated via\ngeneration counter, no duplicate event)
Live --&gt; Deleted: delete(key)\n('delete' event, TTL cancelled)
Live --&gt; Expired: timeout elapses\n('expire' event)
Deleted --&gt; [*]
Expired --&gt; [*]
</code></pre>
        <p>Expiry fires its own <code>'expire'</code> event on <code>subscribe()</code>, distinct from
            <code>'delete'</code>:</p>
        <pre><code class="language-python">def on_change(key, event, old, new):
    print(key, event, old, '-&gt;', new)

ld.subscribe(on_change)
ld.set('temp', 1, ttl=1)
# ... after 1 second ...
# temp expire 1 -&gt; None
</code></pre>
        <p>Re-setting a key's TTL before it fires correctly replaces the old deadline via an internal generation counter
            — the earlier schedule is invalidated, not left to fire alongside the new one, so you'll never see a
            spurious duplicate expiry event.</p>
        <hr>
        <h2>7. Reactive subscriptions</h2>
        <pre><code class="language-python">def on_change(key, event, old_value, new_value):
    print(f'{key}: {event} {old_value!r} -&gt; {new_value!r}')

sub = ld.subscribe(on_change)                  # every key
sub_foo = ld.subscribe(on_change, key='foo')   # just 'foo'

ld.set('foo', 1)     # foo: set None -&gt; 1
ld.delete('foo')     # foo: delete 1 -&gt; None

sub.cancel()  # stop receiving notifications
</code></pre>
        <pre><code class="language-mermaid">sequenceDiagram
participant Caller
participant Store as ReactiveStore
participant Sub1 as subscriber (all keys)
participant Sub2 as subscriber (key='foo')

Caller-&gt;&gt;Store: set('foo', 1)
Store-&gt;&gt;Store: build new snapshot, swap
Store-&gt;&gt;Sub1: on_change('foo', 'set', None, 1)
Store-&gt;&gt;Sub2: on_change('foo', 'set', None, 1)
Store--&gt;&gt;Caller: return (after callbacks run)
note right of Sub1: callback raises? caught + logged,\nnever breaks the write path
</code></pre>
        <p><code>event</code> is one of <code>'set'</code>, <code>'delete'</code>, <code>'expire'</code>. Callbacks run
            <strong>synchronously</strong>, in the thread that made the change, immediately after that write succeeds —
            keep them fast, since a slow callback delays that
            <code>set()</code>/<code>delete()</code>/<code>atomic()</code> call from returning. A subscriber that raises
            is caught and logged (via <code>logging.getLogger("nimbuskv")</code>) rather than propagating into the write
            path.</p>
        <p>As of v3.0.1, <strong><code>atomic()</code> updates fire notifications correctly</strong>, same as
            <code>set()</code>.</p>
        <hr>
        <h2>8. Atomic compound updates</h2>
        <pre><code class="language-python">ld.set('counter', 0)
ld.atomic('counter', lambda v: v + 1)   # -&gt; 1, safe under concurrent writers
</code></pre>
        <p><code>atomic()</code> replaces manual locking: instead of holding a lock while reading-modifying-writing a
            key, it applies your function via the retry-on-conflict path — no lock is ever held while your function
            runs. Your function must be <strong>pure</strong> (no side effects), since it may run more than once under
            contention.</p>
        <pre><code class="language-mermaid">flowchart TD
A[atomic key, fn] --&gt; B[Read current value\nfrom snapshot]
B --&gt; C[Compute new value = fn old_value]
C --&gt; D{CAS swap succeeds?}
D -- Yes --&gt; E[Fire subscribe notification]
E --&gt; F[Return new value]
D -- "No — another writer won" --&gt; B
</code></pre>
        <pre><code class="language-python">import threading

ld.set('counter', 0)

def worker():
    for _ in range(1000):
        ld.atomic('counter', lambda v: v + 1)

threads = [threading.Thread(target=worker) for _ in range(10)]
[t.start() for t in threads]
[t.join() for t in threads]

print(ld.get('counter'))  # 10000, exactly - no lost updates
</code></pre>
        <hr>
        <h2>9. Batch operations</h2>
        <pre><code class="language-python">ld.mset({'a': 1, 'b': 2})        # one atomic swap for both keys
ld.mget(['a', 'b', 'missing'])   # {'a': 1, 'b': 2, 'missing': None}
</code></pre>
        <p><code>mset()</code> matters beyond convenience: setting several related keys in one swap means readers never
            observe a partially-applied update.</p>
        <pre><code class="language-mermaid">flowchart LR
subgraph "mset({'account_a': 90, 'account_b': 110})"
direction LR
S1[Old snapshot\na=100, b=100] --&gt; S2[New snapshot\na=90, b=110]
end
R[Any concurrent reader] -. sees only .-&gt; S1
R -. or only .-&gt; S2
R -. never sees .-&gt; X["a=90, b=100 (torn state)"]
style X stroke:#f00,stroke-dasharray: 5 5
</code></pre>
        <pre><code class="language-python">ld.mset({'account_a': 90, 'account_b': 110})  # both change together, atomically
</code></pre>
        <p><code>mset()</code> also accepts a shared <code>ttl</code> applied to every key in the batch.</p>
        <hr>
        <h2>10. <code>wait_for</code> — thread coordination without polling</h2>
        <pre><code class="language-python">import threading

def consumer():
    result = ld.wait_for('job:status', lambda v: v == 'done', timeout=30)
    print('unblocked with:', result)

threading.Thread(target=consumer).start()
# ... elsewhere, another thread ...
ld.set('job:status', 'done')  # consumer's wait_for() returns right here
</code></pre>
        <pre><code class="language-mermaid">sequenceDiagram
participant C as Consumer thread
participant Store as ReactiveStore
participant P as Producer thread

C-&gt;&gt;Store: wait_for('job:status', pred, timeout=30)
activate Store
note right of Store: internally subscribes,\nblocks thread on condition\n(no sleep-and-poll loop)
P-&gt;&gt;Store: set('job:status', 'done')
Store-&gt;&gt;Store: notify subscribers
Store--&gt;&gt;C: predicate true → unblock, return 'done'
deactivate Store
</code></pre>
        <p>Blocks the calling thread until <code>predicate(current_value)</code> is true, driven by the subscription
            system. Raises <code>TimeoutError</code> if <code>timeout</code> elapses first. Works correctly whether the
            triggering change comes from <code>set()</code>, <code>mset()</code>, or <code>atomic()</code> — as of
            v3.0.1, this is exactly the code path the v3.0.0 bug affected.</p>
        <p>See <a
                href="https://github.com/hemanshu03/NimbusKV/blob/v3.0.1-release/examples/worker_pool.py"><code>examples/worker_pool.py</code></a>
            for a full producer/consumer example.</p>
        <hr>
        <h2>11. Async</h2>
        <pre><code class="language-python">import asyncio
from nimbuskv import NimbusKV

async def main():
    ld = NimbusKV()
    await ld.aset('bar', 'hello')
    print(await ld.aget('bar'))
    ld.stop()

asyncio.run(main())
</code></pre>
        <pre><code class="language-mermaid">flowchart TD
A["await ld.aset(key, value)"] --&gt; B{Backend attached?}
B -- "memory only" --&gt; C[Runs inline, no thread spawned\n— genuinely non-blocking]
B -- "sqlite / redis" --&gt; D[In-memory part: inline, non-blocking]
D --&gt; E[Persistence write: delegated to\nthread-pool executor]
</code></pre>
        <p>For the default in-memory backend,
            <code>aget</code>/<code>aset</code>/<code>adelete</code>/<code>aexists</code> are <strong>genuinely
                non-blocking</strong> — no thread spawned, since there's no real I/O to hide behind an executor. When a
            real backend (SQLite/Redis) is attached, <em>only</em> the persistence write is delegated to a thread-pool
            executor; the in-memory part of every operation still never blocks.</p>
        <hr>
        <h2>12. Persistence backends</h2>
        <pre><code class="language-python">ld = NimbusKV(backend='sqlite:/path/to/store.db')
ld = NimbusKV(backend='redis://localhost:6379/0')
</code></pre>
        <pre><code class="language-mermaid">flowchart LR
App[Your code] --&gt;|"get() / keys() / items()"| Mem[(In-memory snapshot\nsource of truth)]
App --&gt;|"set() / delete() / atomic()"| Mem
Mem -.write-through only, never read.-&gt; PB{Persistence Backend}
PB --&gt; Null[NullBackend\n'memory']
PB --&gt; Sqlite[SQLiteBackend]
PB --&gt; Redis[RedisBackend]
Sqlite --&gt;|"on startup: load_all()"| Mem
Redis --&gt;|"on startup: load_all()"| Mem
</code></pre>
        <p>State is rehydrated from the backend on startup automatically; already-expired keys are skipped during
            rehydration. A backend is a <strong>write-through mirror only</strong> — it never sits on the read path.</p>
        <p>If you need a custom backend, subclass <code>PersistenceBackend</code>:</p>
        <pre><code class="language-python">from nimbuskv.modules.persistence import PersistenceBackend

class MyBackend(PersistenceBackend):
    def load_all(self):
        return []  # [(key, value, expire_at_or_None), ...]
    def persist_set(self, key, value, expire_at):
        ...
    def persist_delete(self, key):
        ...

ld = NimbusKV(backend=MyBackend())
</code></pre>
        <p>See <a
                href="https://github.com/hemanshu03/NimbusKV/blob/v3.0.1-release/examples/session_store.py"><code>examples/session_store.py</code></a>
            for a realistic TTL + persistence usage pattern.</p>
        <hr>
        <h2>13. Architecture</h2>
        <pre><code class="language-mermaid">graph TD
subgraph Public["NimbusKV — public API"]
direction TB
end

Public --&gt; RS["ReactiveStore\nin-memory, immutable-snapshot,\noptimistic-concurrency core"]
Public --&gt; ES["ExpiryScheduler\nbackground thread, min-heap,\nfires TTL expiry against the store"]
Public --&gt; PBk["PersistenceBackend\nwrite-through mirror +\nstartup rehydration"]

RS --&gt; RS1["readers: lock-free, always"]
RS --&gt; RS2["writers: build new snapshot,\natomic swap, retry on conflict"]
RS --&gt; RS3["adapts to LOCK_FREE_MODE\n(free-threaded vs GIL, detected once)"]

PBk --&gt; Null[NullBackend]
PBk --&gt; Sqlite[SQLiteBackend]
PBk --&gt; Redis[RedisBackend]
</code></pre>
        <p><strong>Why not "true" lock-free CAS?</strong> Python (free-threaded or not) doesn't expose a language-level
            atomic compare-and-swap to pure-Python code. What CPython does guarantee is that a single reference write
            isn't torn — readers always see either the fully-old or fully-new snapshot, never a half-written one.
            Readers exploit that directly (no lock, ever). Writers still need to detect "did I win the race," so the
            compare-and-swap step itself is guarded by a lock held only for that single comparison+assignment —
            nanoseconds, not the whole operation. This is the same pattern software-transactional-memory systems use in
            languages without native atomics.</p>
        <pre><code class="language-mermaid">sequenceDiagram
participant W1 as Writer A
participant W2 as Writer B
participant Lock as CAS guard (nanoseconds only)
participant Snap as Current Snapshot ref

W1-&gt;&gt;W1: build candidate snapshot (no lock)
W2-&gt;&gt;W2: build candidate snapshot (no lock)
W1-&gt;&gt;Lock: acquire (compare+assign)
Lock-&gt;&gt;Snap: swap → A's snapshot
Lock--&gt;&gt;W1: won
W1-&gt;&gt;Lock: release
W2-&gt;&gt;Lock: acquire (compare+assign)
Lock--&gt;&gt;W2: lost — snapshot changed underneath
W2-&gt;&gt;W2: retry: re-read + rebuild candidate
W2-&gt;&gt;Lock: acquire again
Lock-&gt;&gt;Snap: swap → B's snapshot
Lock--&gt;&gt;W2: won
</code></pre>
        <p>For the full generated API surface (every class, method,
            <code>Args</code>/<code>Returns</code>/<code>Example</code>), see <a
                href="https://github.com/hemanshu03/NimbusKV/blob/v3.0.1-release/dev/API_REFERENCE.md"><code>dev/API_REFERENCE.md</code></a>.
        </p>
        <hr>
        <h2>14. Testing and CI</h2>
        <pre><code class="language-bash">pytest tests/ -v
</code></pre>
        <p>Runs the full suite (36 tests as of this release) covering:</p>
        <ul>
            <li>Core CRUD and iteration</li>
            <li>Concurrency correctness under contention (no lost updates across many threads)</li>
            <li>TTL expiry, event semantics, and the reschedule-doesn't-leave-a-stale-entry guarantee</li>
            <li>Reactive subscriptions, including the <code>atomic()</code> regression tests for the bug fixed in this
                release</li>
            <li>Async behavior, including verifying the in-memory path spawns no thread</li>
            <li>SQLite and Redis persistence, including rehydration after a simulated restart</li>
        </ul>
        <pre><code class="language-mermaid">flowchart LR
Push[push / PR] --&gt; Matrix{CI Matrix}
Matrix --&gt; A["Python 3.9–3.13\nLinux / macOS / Windows"]
Matrix --&gt; B["Free-threaded 3.13t / 3.14t\nLinux only"]
B --&gt; C[Confirm GIL actually disabled]
C --&gt; D[Run concurrency benchmark\ntestfile.py]
A --&gt; E[pytest tests/ -v]
D --&gt; F[Report status]
E --&gt; F
</code></pre>
        <hr>
        <h2>15. What's explicitly not in this version</h2>
        <ul>
            <li><strong>Sandboxed callback execution.</strong> A pre-3.0 version had a "sandbox" for callbacks; it was
                actually just a timeout wrapper, not real isolation, so calling it a sandbox was misleading. It was
                dropped rather than kept under a false name. Real isolation (subprocess/WASM-based) is a planned future
                addition.</li>
            <li><strong>Manual locking (<code>lock()</code>/<code>unlock()</code>).</strong> Doesn't fit an
                optimistic-concurrency design — <code>atomic()</code> is the replacement.</li>
        </ul>
        <hr>
        <h2>16. License</h2>
        <p>GPL-3.0. See <a href="https://github.com/hemanshu03/NimbusKV/blob/latest/LICENSE"><code>LICENSE</code></a>.
        </p>
        <hr>
        <h2>17. Contributing</h2>
        <p>See <a
                href="https://github.com/hemanshu03/NimbusKV/blob/latest/CONTRIBUTING.md"><code>CONTRIBUTING.md</code></a>.
            Free-threaded (3.13t/3.14t) testing and bug reports are the most valuable contribution right now — it's the
            newest, least battle-tested part of the runtime story.</p>
        <hr>
        <h2>Quick reference: decision guide</h2>
        <pre><code class="language-mermaid">flowchart TD
Start([What do you need?]) --&gt; Q1{Just get/set values?}
Q1 -- Yes --&gt; Basic["set() / get() / delete()"]
Q1 -- No --&gt; Q2{Read-modify-write\nunder concurrency?}
Q2 -- Yes --&gt; Atomic["atomic(key, fn)"]
Q2 -- No --&gt; Q3{Multiple keys must\nchange together?}
Q3 -- Yes --&gt; Mset["mset({...})"]
Q3 -- No --&gt; Q4{React to changes\nas they happen?}
Q4 -- Yes --&gt; Sub["subscribe(callback)"]
Q4 -- No --&gt; Q5{Block a thread until\na condition is true?}
Q5 -- Yes --&gt; Wait["wait_for(key, predicate)"]
Q5 -- No --&gt; Q6{Need data to survive\na restart?}
Q6 -- Yes --&gt; Persist["backend='sqlite:...' or 'redis://...'"]
Q6 -- No --&gt; Basic
</code></pre>
    </body>

    </html><!--EndFragment-->
</body>

</html># NimbusKV Wiki

**Reactive, TTL-aware, optimistic-concurrency key/value store for Python.**

![version](https://img.shields.io/badge/version-3.0.1-blue) ![python](https://img.shields.io/badge/python-3.9%2B-blue)
![license](https://img.shields.io/badge/license-GPL--3.0-lightgrey)
![tests](https://img.shields.io/badge/tests-36%20passing-brightgreen)

> This wiki tracks the `latest` branch (currently **v3.0.1**). For the original
[v3.0.0](https://github.com/hemanshu03/NimbusKV/blob/v3.0.0-release/docs/v3.0.0.md) architecture writeup, see
[`v3.0.0`](https://github.com/hemanshu03/NimbusKV/blob/v3.0.0-release/docs/v3.0.0.md).

## Table of contents

1.
[[Overview](https://github.com/hemanshu03/NimbusKV/wiki#1-overview-1)](https://github.com/hemanshu03/NimbusKV/wiki#1-overview-1)
2. [[What's new in
v3.0.1](https://github.com/hemanshu03/NimbusKV/wiki#2-whats-new-in-v301)](https://github.com/hemanshu03/NimbusKV/wiki#2-whats-new-in-v301)
3.
[[Install](https://github.com/hemanshu03/NimbusKV/wiki#3-install)](https://github.com/hemanshu03/NimbusKV/wiki#3-install)
4. [[Quick
start](https://github.com/hemanshu03/NimbusKV/wiki#4-quick-start)](https://github.com/hemanshu03/NimbusKV/wiki#4-quick-start)
5. [[Core
API](https://github.com/hemanshu03/NimbusKV/wiki#5-core-api)](https://github.com/hemanshu03/NimbusKV/wiki#5-core-api)
6. [[TTL](https://github.com/hemanshu03/NimbusKV/wiki#6-ttl)](https://github.com/hemanshu03/NimbusKV/wiki#6-ttl)
7. [[Reactive
subscriptions](https://github.com/hemanshu03/NimbusKV/wiki#7-reactive-subscriptions)](https://github.com/hemanshu03/NimbusKV/wiki#7-reactive-subscriptions)
8. [[Atomic compound
updates](https://github.com/hemanshu03/NimbusKV/wiki#8-atomic-compound-updates)](https://github.com/hemanshu03/NimbusKV/wiki#8-atomic-compound-updates)
9. [[Batch
operations](https://github.com/hemanshu03/NimbusKV/wiki#9-batch-operations)](https://github.com/hemanshu03/NimbusKV/wiki#9-batch-operations)
10. [`wait_for` — thread
coordination](https://github.com/hemanshu03/NimbusKV/wiki#10-wait_for--thread-coordination-without-polling)
11.
[[Async](https://github.com/hemanshu03/NimbusKV/wiki#11-async)](https://github.com/hemanshu03/NimbusKV/wiki#11-async)
12. [[Persistence
backends](https://github.com/hemanshu03/NimbusKV/wiki#12-persistence-backends)](https://github.com/hemanshu03/NimbusKV/wiki#12-persistence-backends)
13.
[[Architecture](https://github.com/hemanshu03/NimbusKV/wiki#13-architecture)](https://github.com/hemanshu03/NimbusKV/wiki#13-architecture)
14. [[Testing &
CI](https://github.com/hemanshu03/NimbusKV/wiki#14-testing-and-ci)](https://github.com/hemanshu03/NimbusKV/wiki#14-testing-and-ci)
15. [[What's explicitly not in this
version](https://github.com/hemanshu03/NimbusKV/wiki#15-whats-explicitly-not-in-this-version)](https://github.com/hemanshu03/NimbusKV/wiki#15-whats-explicitly-not-in-this-version)
16.
[[License](https://github.com/hemanshu03/NimbusKV/wiki#16-license)](https://github.com/hemanshu03/NimbusKV/wiki#16-license)
17.
[[Contributing](https://github.com/hemanshu03/NimbusKV/wiki#17-contributing)](https://github.com/hemanshu03/NimbusKV/wiki#17-contributing)

---

## 1. Overview

NimbusKV is a lock-free-reads, optimistic-concurrency key/value store built around one idea: **the store is an immutable
snapshot, and every write is "build a new snapshot, try to swap it in, retry if you lost the race."**

```mermaid
flowchart LR
subgraph Callers
R1[Reader thread]
R2[Reader thread]
W1[Writer thread]
W2[Writer thread]
end

R1 -- "get() / keys() / items()" --> SNAP[Current Snapshot\nimmutable]
R2 -- "get() / keys() / items()" --> SNAP

W1 -- "1. build new snapshot" --> NEW1[Candidate Snapshot A]
W2 -- "1. build new snapshot" --> NEW2[Candidate Snapshot B]
NEW1 -- "2. CAS swap" --> SNAP
NEW2 -- "2. CAS swap (loses race → retries)" --> NEW1

SNAP -.write-through mirror.-> PB[(Persistence Backend)]
```

Key properties:

| Property | Behavior |
|---|---|
| Reads | Never block — always read the current immutable snapshot |
| Writes | Never lock the whole store — build → swap → retry on conflict |
| Concurrency model | Optimistic concurrency / STM-style, not "dict behind a mutex" |
| Runtime | One codebase, auto-adapts to GIL vs free-threaded Python |
| Reactivity | `subscribe()` push, `wait_for()` blocking-without-polling |
| TTL | Built-in expiry with its own `'expire'` event |
| Persistence | Optional write-through mirror (memory / SQLite / Redis); never on the read path |

---

## 2. What's new in v3.0.1

### Fixed: `atomic()` now notifies subscribers

In v3.0.0, `atomic()` updated the value correctly but bypassed the notification path entirely, so `subscribe()` and
anything built on it (including `wait_for()`) silently never fired for `atomic()`-driven changes.

```mermaid
sequenceDiagram
participant App as Caller
participant Atomic as atomic()
participant Store as ReactiveStore
participant Sub as subscribe() callbacks

rect rgb(255, 235, 235)
note over App,Sub: v3.0.0 — bug
App->>Atomic: atomic('counter', +1)
Atomic->>Store: internal update (direct)
Store-->>Atomic: new value
Atomic-->>App: return new value
note right of Sub: notify_subscribers() never called
end

rect rgb(230, 255, 230)
note over App,Sub: v3.0.1 — fixed
App->>Atomic: atomic('counter', +1)
Atomic->>Store: read-modify-write + notify\n(single indivisible operation)
Store->>Sub: notify_subscribers(key, 'set', old, new)
Store-->>Atomic: new value
Atomic-->>App: return new value
end
```

**Practically:** if you combine `atomic()` with `subscribe()` or `wait_for()`, v3.0.0 would silently do nothing on the
reactive side. v3.0.1 fixes this with no API changes.

### Added
- Real `tests/` suite — 36 tests across CRUD, concurrency, TTL, reactive subscriptions, async, and all persistence
backends.
- CI across standard Python 3.9–3.13 **and** free-threaded 3.13t/3.14t.
- `examples/session_store.py` and `examples/worker_pool.py` — the latter is what caught the `atomic()` bug during
development.
- `dev/API_REFERENCE.md`, generated from docstrings.
- `CONTRIBUTING.md`, `.github/FUNDING.yml`.

### Not changed
Every public API signature from v3.0.0 is identical. This is a bug-fix-plus-infrastructure release.

> **Upgrade path:** `pip install -U nimbuskv` — no code changes required, unless you were relying on the buggy
non-notifying behavior of `atomic()` (nothing reasonably would be).

---

## 3. Install

```bash
pip install nimbuskv
pip install "nimbuskv[redis]" # only if you want the Redis backend
```

Requires Python 3.9+. The lock-free write path activates automatically on free-threaded builds (3.13t/3.14t); standard
Python is still fully correct, just without the extra write-side parallelism.

```mermaid
flowchart TD
A[import nimbuskv] --> B{Free-threaded\nbuild detected?}
B -- "Yes (3.13t / 3.14t)" --> C[LOCK_FREE_MODE = full\nparallel write throughput]
B -- "No (standard CPython)" --> D[LOCK_FREE_MODE = GIL-serialized\nstill correct, less parallel]
C --> E[Detection happens once,\nat import time]
D --> E
```

For contributing / running the test suite locally:

```bash
git clone https://github.com/hemanshu03/NimbusKV.git
cd NimbusKV
pip install -e ".[dev]"
pytest tests/ -v
```

---

## 4. Quick start

```python
from nimbuskv import NimbusKV

ld = NimbusKV() # in-memory, default
ld.set('foo', 123)
print(ld.get('foo')) # 123
ld.stop() # stops the background TTL scheduler thread
```

Or as a context manager, so cleanup happens automatically even on exception:

```python
with NimbusKV() as ld:
ld.set('foo', 123)
print(ld.get('foo'))
```

---

## 5. Core API

### `NimbusKV(backend="memory")`

| Value | Meaning |
|---|---|
| `"memory"` (default) | No persistence — nothing survives a restart. |
| `"sqlite:/path/to/file.db"` | SQLite-backed, file created if missing. |
| `"redis://host:port/db"` | Redis-backed. Requires `pip install "nimbuskv[redis]"`. |
| A `PersistenceBackend` instance | Custom backends or pre-configured clients (e.g. `fakeredis` for testing). |

If the backend already has data, it's loaded into memory before the constructor returns (already-expired keys are
skipped during rehydration).

### `set(key, value, ttl=None)`

```python
ld.set('foo', 123)
ld.set('session:abc', {'user': 'alvin'}, ttl=3600) # expires in 1 hour
```
Setting a key with no `ttl` cancels any previously pending expiry on that key.

### `get(key, default=None)`

```python
ld.get('foo') # 123
ld.get('missing', 'n/a') # 'n/a'
```
Always reads from memory — never touches the persistence backend, so this is fast regardless of backend.

### `delete(key) -> bool`

```python
ld.delete('foo') # True if it existed, False if already gone
```
Also cancels any pending TTL for that key, so a manual delete can't race with a later automatic expiry.

### `exists(key) -> bool`, `key in ld`

```python
ld.exists('foo')
'foo' in ld
```

### `keys()`, `items()`, `len(ld)`, iteration

```python
ld.keys() # point-in-time list of keys
ld.items() # point-in-time list of (key, value) pairs
len(ld)
for k in ld: ...
```
Snapshot-safe: the list you get back won't change under you even while writers are actively modifying the store.

### `repr(ld)`

```python
>>> ld
<NimbusKV size=3 backend=NullBackend>
    ```

    ---

    ## 6. TTL

    ```python
    ld.set('temp', 'value', ttl=5) # expires in 5 seconds
    ```

    ```mermaid
    stateDiagram-v2
    [*] --> Live: set(key, value, ttl=N)
    Live --> Live: set(key, new_value, ttl=M)\n(old deadline invalidated via\ngeneration counter, no duplicate event)
    Live --> Deleted: delete(key)\n('delete' event, TTL cancelled)
    Live --> Expired: timeout elapses\n('expire' event)
    Deleted --> [*]
    Expired --> [*]
    ```

    Expiry fires its own `'expire'` event on `subscribe()`, distinct from `'delete'`:

    ```python
    def on_change(key, event, old, new):
    print(key, event, old, '->', new)

    ld.subscribe(on_change)
    ld.set('temp', 1, ttl=1)
    # ... after 1 second ...
    # temp expire 1 -> None
    ```

    Re-setting a key's TTL before it fires correctly replaces the old deadline via an internal generation counter — the
    earlier schedule is invalidated, not left to fire alongside the new one, so you'll never see a spurious duplicate
    expiry event.

    ---

    ## 7. Reactive subscriptions

    ```python
    def on_change(key, event, old_value, new_value):
    print(f'{key}: {event} {old_value!r} -> {new_value!r}')

    sub = ld.subscribe(on_change) # every key
    sub_foo = ld.subscribe(on_change, key='foo') # just 'foo'

    ld.set('foo', 1) # foo: set None -> 1
    ld.delete('foo') # foo: delete 1 -> None

    sub.cancel() # stop receiving notifications
    ```

    ```mermaid
    sequenceDiagram
    participant Caller
    participant Store as ReactiveStore
    participant Sub1 as subscriber (all keys)
    participant Sub2 as subscriber (key='foo')

    Caller->>Store: set('foo', 1)
    Store->>Store: build new snapshot, swap
    Store->>Sub1: on_change('foo', 'set', None, 1)
    Store->>Sub2: on_change('foo', 'set', None, 1)
    Store-->>Caller: return (after callbacks run)
    note right of Sub1: callback raises? caught + logged,\nnever breaks the write path
    ```

    `event` is one of `'set'`, `'delete'`, `'expire'`. Callbacks run **synchronously**, in the thread that made the
    change, immediately after that write succeeds — keep them fast, since a slow callback delays that
    `set()`/`delete()`/`atomic()` call from returning. A subscriber that raises is caught and logged (via
    `logging.getLogger("nimbuskv")`) rather than propagating into the write path.

    As of v3.0.1, **`atomic()` updates fire notifications correctly**, same as `set()`.

    ---

    ## 8. Atomic compound updates

    ```python
    ld.set('counter', 0)
    ld.atomic('counter', lambda v: v + 1) # -> 1, safe under concurrent writers
    ```

    `atomic()` replaces manual locking: instead of holding a lock while reading-modifying-writing a key, it applies your
    function via the retry-on-conflict path — no lock is ever held while your function runs. Your function must be
    **pure** (no side effects), since it may run more than once under contention.

    ```mermaid
    flowchart TD
    A[atomic key, fn] --> B[Read current value\nfrom snapshot]
    B --> C[Compute new value = fn old_value]
    C --> D{CAS swap succeeds?}
    D -- Yes --> E[Fire subscribe notification]
    E --> F[Return new value]
    D -- "No — another writer won" --> B
    ```

    ```python
    import threading

    ld.set('counter', 0)

    def worker():
    for _ in range(1000):
    ld.atomic('counter', lambda v: v + 1)

    threads = [threading.Thread(target=worker) for _ in range(10)]
    [t.start() for t in threads]
    [t.join() for t in threads]

    print(ld.get('counter')) # 10000, exactly - no lost updates
    ```

    ---

    ## 9. Batch operations

    ```python
    ld.mset({'a': 1, 'b': 2}) # one atomic swap for both keys
    ld.mget(['a', 'b', 'missing']) # {'a': 1, 'b': 2, 'missing': None}
    ```

    `mset()` matters beyond convenience: setting several related keys in one swap means readers never observe a
    partially-applied update.

    ```mermaid
    flowchart LR
    subgraph "mset({'account_a': 90, 'account_b': 110})"
    direction LR
    S1[Old snapshot\na=100, b=100] --> S2[New snapshot\na=90, b=110]
    end
    R[Any concurrent reader] -. sees only .-> S1
    R -. or only .-> S2
    R -. never sees .-> X["a=90, b=100 (torn state)"]
    style X stroke:#f00,stroke-dasharray: 5 5
    ```

    ```python
    ld.mset({'account_a': 90, 'account_b': 110}) # both change together, atomically
    ```

    `mset()` also accepts a shared `ttl` applied to every key in the batch.

    ---

    ## 10. `wait_for` — thread coordination without polling

    ```python
    import threading

    def consumer():
    result = ld.wait_for('job:status', lambda v: v == 'done', timeout=30)
    print('unblocked with:', result)

    threading.Thread(target=consumer).start()
    # ... elsewhere, another thread ...
    ld.set('job:status', 'done') # consumer's wait_for() returns right here
    ```

    ```mermaid
    sequenceDiagram
    participant C as Consumer thread
    participant Store as ReactiveStore
    participant P as Producer thread

    C->>Store: wait_for('job:status', pred, timeout=30)
    activate Store
    note right of Store: internally subscribes,\nblocks thread on condition\n(no sleep-and-poll loop)
    P->>Store: set('job:status', 'done')
    Store->>Store: notify subscribers
    Store-->>C: predicate true → unblock, return 'done'
    deactivate Store
    ```

    Blocks the calling thread until `predicate(current_value)` is true, driven by the subscription system. Raises
    `TimeoutError` if `timeout` elapses first. Works correctly whether the triggering change comes from `set()`,
    `mset()`, or `atomic()` — as of v3.0.1, this is exactly the code path the v3.0.0 bug affected.

    See
    [`[examples/worker_pool.py](https://github.com/hemanshu03/NimbusKV/blob/v3.0.1-release/examples/worker_pool.py)`](https://github.com/hemanshu03/NimbusKV/blob/v3.0.1-release/examples/worker_pool.py)
    for a full producer/consumer example.

    ---

    ## 11. Async

    ```python
    import asyncio
    from nimbuskv import NimbusKV

    async def main():
    ld = NimbusKV()
    await ld.aset('bar', 'hello')
    print(await ld.aget('bar'))
    ld.stop()

    asyncio.run(main())
    ```

    ```mermaid
    flowchart TD
    A["await ld.aset(key, value)"] --> B{Backend attached?}
    B -- "memory only" --> C[Runs inline, no thread spawned\n— genuinely non-blocking]
    B -- "sqlite / redis" --> D[In-memory part: inline, non-blocking]
    D --> E[Persistence write: delegated to\nthread-pool executor]
    ```

    For the default in-memory backend, `aget`/`aset`/`adelete`/`aexists` are **genuinely non-blocking** — no thread
    spawned, since there's no real I/O to hide behind an executor. When a real backend (SQLite/Redis) is attached,
    *only* the persistence write is delegated to a thread-pool executor; the in-memory part of every operation still
    never blocks.

    ---

    ## 12. Persistence backends

    ```python
    ld = NimbusKV(backend='sqlite:/path/to/store.db')
    ld = NimbusKV(backend='redis://localhost:6379/0')
    ```

    ```mermaid
    flowchart LR
    App[Your code] -->|"get() / keys() / items()"| Mem[(In-memory snapshot\nsource of truth)]
    App -->|"set() / delete() / atomic()"| Mem
    Mem -.write-through only, never read.-> PB{Persistence Backend}
    PB --> Null[NullBackend\n'memory']
    PB --> Sqlite[SQLiteBackend]
    PB --> Redis[RedisBackend]
    Sqlite -->|"on startup: load_all()"| Mem
    Redis -->|"on startup: load_all()"| Mem
    ```

    State is rehydrated from the backend on startup automatically; already-expired keys are skipped during rehydration.
    A backend is a **write-through mirror only** — it never sits on the read path.

    If you need a custom backend, subclass `PersistenceBackend`:

    ```python
    from nimbuskv.modules.persistence import PersistenceBackend

    class MyBackend(PersistenceBackend):
    def load_all(self):
    return [] # [(key, value, expire_at_or_None), ...]
    def persist_set(self, key, value, expire_at):
    ...
    def persist_delete(self, key):
    ...

    ld = NimbusKV(backend=MyBackend())
    ```

    See
    [`[examples/session_store.py](https://github.com/hemanshu03/NimbusKV/blob/v3.0.1-release/examples/session_store.py)`](https://github.com/hemanshu03/NimbusKV/blob/v3.0.1-release/examples/session_store.py)
    for a realistic TTL + persistence usage pattern.

    ---

    ## 13. Architecture

    ```mermaid
    graph TD
    subgraph Public["NimbusKV — public API"]
    direction TB
    end

    Public --> RS["ReactiveStore\nin-memory, immutable-snapshot,\noptimistic-concurrency core"]
    Public --> ES["ExpiryScheduler\nbackground thread, min-heap,\nfires TTL expiry against the store"]
    Public --> PBk["PersistenceBackend\nwrite-through mirror +\nstartup rehydration"]

    RS --> RS1["readers: lock-free, always"]
    RS --> RS2["writers: build new snapshot,\natomic swap, retry on conflict"]
    RS --> RS3["adapts to LOCK_FREE_MODE\n(free-threaded vs GIL, detected once)"]

    PBk --> Null[NullBackend]
    PBk --> Sqlite[SQLiteBackend]
    PBk --> Redis[RedisBackend]
    ```

    **Why not "true" lock-free CAS?** Python (free-threaded or not) doesn't expose a language-level atomic
    compare-and-swap to pure-Python code. What CPython does guarantee is that a single reference write isn't torn —
    readers always see either the fully-old or fully-new snapshot, never a half-written one. Readers exploit that
    directly (no lock, ever). Writers still need to detect "did I win the race," so the compare-and-swap step itself is
    guarded by a lock held only for that single comparison+assignment — nanoseconds, not the whole operation. This is
    the same pattern software-transactional-memory systems use in languages without native atomics.

    ```mermaid
    sequenceDiagram
    participant W1 as Writer A
    participant W2 as Writer B
    participant Lock as CAS guard (nanoseconds only)
    participant Snap as Current Snapshot ref

    W1->>W1: build candidate snapshot (no lock)
    W2->>W2: build candidate snapshot (no lock)
    W1->>Lock: acquire (compare+assign)
    Lock->>Snap: swap → A's snapshot
    Lock-->>W1: won
    W1->>Lock: release
    W2->>Lock: acquire (compare+assign)
    Lock-->>W2: lost — snapshot changed underneath
    W2->>W2: retry: re-read + rebuild candidate
    W2->>Lock: acquire again
    Lock->>Snap: swap → B's snapshot
    Lock-->>W2: won
    ```

    For the full generated API surface (every class, method, `Args`/`Returns`/`Example`), see
    [`[dev/API_REFERENCE.md](https://github.com/hemanshu03/NimbusKV/blob/v3.0.1-release/dev/API_REFERENCE.md)`](https://github.com/hemanshu03/NimbusKV/blob/v3.0.1-release/dev/API_REFERENCE.md).

    ---

    ## 14. Testing and CI

    ```bash
    pytest tests/ -v
    ```

    Runs the full suite (36 tests as of this release) covering:
    - Core CRUD and iteration
    - Concurrency correctness under contention (no lost updates across many threads)
    - TTL expiry, event semantics, and the reschedule-doesn't-leave-a-stale-entry guarantee
    - Reactive subscriptions, including the `atomic()` regression tests for the bug fixed in this release
    - Async behavior, including verifying the in-memory path spawns no thread
    - SQLite and Redis persistence, including rehydration after a simulated restart

    ```mermaid
    flowchart LR
    Push[push / PR] --> Matrix{CI Matrix}
    Matrix --> A["Python 3.9–3.13\nLinux / macOS / Windows"]
    Matrix --> B["Free-threaded 3.13t / 3.14t\nLinux only"]
    B --> C[Confirm GIL actually disabled]
    C --> D[Run concurrency benchmark\ntestfile.py]
    A --> E[pytest tests/ -v]
    D --> F[Report status]
    E --> F
    ```

    ---

    ## 15. What's explicitly not in this version

    - **Sandboxed callback execution.** A pre-3.0 version had a "sandbox" for callbacks; it was actually just a timeout
    wrapper, not real isolation, so calling it a sandbox was misleading. It was dropped rather than kept under a false
    name. Real isolation (subprocess/WASM-based) is a planned future addition.
    - **Manual locking (`lock()`/`unlock()`).** Doesn't fit an optimistic-concurrency design — `atomic()` is the
    replacement.

    ---

    ## 16. License

    GPL-3.0. See
    [`[LICENSE](https://github.com/hemanshu03/NimbusKV/blob/latest/LICENSE)`](https://github.com/hemanshu03/NimbusKV/blob/latest/LICENSE).

    ---

    ## 17. Contributing

    See
    [`[CONTRIBUTING.md](https://github.com/hemanshu03/NimbusKV/blob/latest/CONTRIBUTING.md)`](https://github.com/hemanshu03/NimbusKV/blob/latest/CONTRIBUTING.md).
    Free-threaded (3.13t/3.14t) testing and bug reports are the most valuable contribution right now — it's the newest,
    least battle-tested part of the runtime story.

    ---

    ## Quick reference: decision guide

    ```mermaid
    flowchart TD
    Start([What do you need?]) --> Q1{Just get/set values?}
    Q1 -- Yes --> Basic["set() / get() / delete()"]
    Q1 -- No --> Q2{Read-modify-write\nunder concurrency?}
    Q2 -- Yes --> Atomic["atomic(key, fn)"]
    Q2 -- No --> Q3{Multiple keys must\nchange together?}
    Q3 -- Yes --> Mset["mset({...})"]
    Q3 -- No --> Q4{React to changes\nas they happen?}
    Q4 -- Yes --> Sub["subscribe(callback)"]
    Q4 -- No --> Q5{Block a thread until\na condition is true?}
    Q5 -- Yes --> Wait["wait_for(key, predicate)"]
    Q5 -- No --> Q6{Need data to survive\na restart?}
    Q6 -- Yes --> Persist["backend='sqlite:...' or 'redis://...'"]
    Q6 -- No --> Basic
    ```