# Research: sources/rust/src/tools/miri/src/concurrency/sync.rs

## Purpose
This file implements Miri's in-memory metadata for synchronization primitives: mutexes, read-write locks, condition variables, futexes, and generic synchronization objects attached to allocations. It provides the internal operations used by platform and standard-library shims to block and unblock interpreted threads while preserving happens-before relationships for data-race detection.

## Important APIs and Data Structures
- `AccessKind` identifies read, write, and deallocation checks for sync metadata.
- `SyncObj` is a trait for metadata attached to an allocation offset, including access validation and deletion-on-write behavior.
- `MutexRef`, `RwLockRef`, `CondvarRef`, and `FutexRef` are `Rc<RefCell<_>>` handles around internal state.
- `Mutex` tracks owner, recursion count, wait queue, and unlock clock.
- `RwLock` tracks writer, per-thread reader counts, writer and reader queues, and separate clocks for unlocked state and current readers.
- `Condvar` and `Futex` track wait queues plus clocks for signal/wake synchronization.
- Public extension methods handle sync-object lookup and initialization, mutex lock/unlock/blocking, rwlock reader/writer operations, condvar wait/signal, and futex wait/wake.

## Control Flow
Synchronization objects are lazily attached to mutable live allocation bytes through `get_sync_or_init`. Immovable objects with static initialization use a one-byte init flag protocol and register metadata that is deleted on writes. Mutex lock sets or re-enters ownership and acquires the unlock clock; unlock decrements the count, releases the clock when fully unlocked, and wakes one waiter. Rwlock reader and writer paths maintain separate queues, wake writers preferentially after writer unlocks, and wake all readers when no writer is pending. Condvar wait unlocks the mutex, queues the thread, blocks it with an optional deadline, then reacquires the mutex when signaled or timed out. Futex wait stores a bitset-filtered waiter; wake releases a clock and unblocks up to `count` matching waiters.

## Dependencies
This file depends on Miri allocation metadata (`AllocExtra.sync_objs`), pointer access checks, scalar writes, `BlockReason`, `DynUnblockCallback`, `UnblockKind`, `VClock`, `ThreadId`, `Deadline`, and rustc `Size`. It uses `FxHashMap` for rwlock reader counts and standard `Rc<RefCell<_>>` for shared mutable shim state.

## Integration Points
Platform shim code calls these methods to implement pthreads, Windows synchronization, futexes, and standard-library locks. The data-race detector uses the acquire/release clock operations to model synchronization. Allocation access logic uses `SyncObj::on_access` and `delete_on_write` to validate or remove metadata when user memory is accessed. Thread scheduling observes blocked states through `BlockReason` and executes callbacks on unblock.

## Risks
Many protocol violations are assertions rather than user-facing errors, so shims must check user-level UB before invoking lower-level operations. Reentrant mutex waits on condition variables are explicitly unsupported. Writer preference in rwlocks can starve readers, as documented in the code. RefCell borrow lifetimes require careful `drop` before unblocking because callbacks may re-enter the same synchronization object. Timeout and wake paths must remove waiters exactly once to avoid stale blocked-thread references.

## Test and Build Signals
Relevant signals include Miri tests for mutex ownership and recursion, rwlock reader/writer fairness and invalid unlocks, condition variable signal and timeout paths, futex bitset wake filtering, immovable static initialization, and data-race happens-before behavior. Build coverage should include Unix, Windows, and macOS shims because they exercise different sync-object protocols.
