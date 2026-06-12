# Research: sources/rust/compiler/rustc_thread_pool/src/latch.rs

## Purpose
Defines internal latch primitives used to signal job completion, scope completion, worker priming/stopping, and termination across the thread pool.

## Important APIs/Data Structures
`Latch` is an unsafe trait with `set(*const Self)`. `AsCoreLatch` exposes the underlying `CoreLatch`. `CoreLatch` has states `UNSET`, `SLEEPY`, `SLEEPING`, and `SET`. `SpinLatch` wakes a target worker in a registry. `LockLatch` uses `Mutex<bool>` and `Condvar` for blocking waits. `OnceLatch` supports one-time registry-owned notifications. `CountLatch` tracks a counter for scopes and broadcasts and can be stealing or blocking. `LatchRef` wraps a raw pointer without implying dereferenceability during `set`.

## Control Flow
Waiters probe a latch, may transition through sleepy/sleeping states, and are notified when setters call `set`. `SpinLatch::set` reads registry/index before setting the core latch because setting can wake a thread that deallocates the latch. `CountLatch::set` decrements and only signals when the counter reaches zero.

## Dependencies
Depends on atomics, `Arc<Registry>`, `WorkerThread`, condition variables, and `JobRef` for wait filtering in count latches.

## Integration Points
Used by `StackJob`, `join`, `scope`, `broadcast`, `registry` worker loops, and thread-pool startup/shutdown. Sleep-state transitions integrate with `sleep` to avoid lost wakeups.

## Risks
Memory ordering is central: seq-cst operations prevent missed wakeups in tickle-then-sleep races, and acquire loads make pre-set effects visible. The unsafe `set` API allows the latch pointer to become invalid during the call. CountLatch must balance increments and sets exactly.

## Test/Build Signals
Covered indirectly by all scheduling tests, especially broadcast sleep race, scope completion, join panic tests, and registry startup/shutdown integration tests. Deadlocks or hangs are the primary failure signal.
