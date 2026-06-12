# Research: sources/rust/src/tools/miri/src/concurrency/init_once.rs

## Purpose
This file models one-time initialization primitives for Miri shims. It tracks whether initialization is unstarted, in progress, or complete, queues waiting threads, and records happens-before relationships with a vector clock.

## Important APIs and Data Structures
- `InitOnceStatus` has `Uninitialized`, `Begun`, and `Complete` states.
- `InitOnce` stores `status`, a FIFO `waiters` queue, and a `VClock`.
- `InitOnceRef` is an `Rc<RefCell<InitOnce>>` handle used by shim objects and implements `VisitProvenance`.
- Public extension methods include `init_once_enqueue_and_block`, `init_once_complete`, `init_once_fail`, and `init_once_observe_completed`.

## Control Flow
Callers inspect the status through `InitOnceRef::status`. When initialization starts, `begin` asserts the state is `Uninitialized` and marks it `Begun`. Threads that cannot proceed are pushed into `waiters` and blocked with `BlockReason::InitOnce`. Completion asserts the state is `Begun`, marks it `Complete`, stores the current release clock, takes the waiter queue, and unblocks every waiter. Failure returns the status to `Uninitialized`, records a release clock, and wakes one waiter so another thread can attempt initialization. Observing a completed init acquires the stored clock.

## Dependencies
The file depends on `VecDeque`, `Rc<RefCell<_>>`, Miri `ThreadId`, `BlockReason`, unblock callbacks, `VClock`, and provenance visiting traits. It relies on thread blocking and vector-clock acquire/release methods from the wider concurrency subsystem.

## Integration Points
OS and standard-library shims for once-style initialization use `InitOnceRef` to coordinate multiple interpreted threads. The vector-clock operations integrate with the data-race detector so successful initialization happens-before later observers. Blocking integrates with `ThreadManager` through `BlockReason::InitOnce` and unblock callbacks provided by the caller.

## Risks
The implementation uses assertions for invalid state transitions, so shim callers must enforce correct protocols before calling `begin`, `complete`, `fail`, or `observe_completed`. Failure wakes only one waiter, which matches retry behavior but depends on callers ensuring progress. `Rc<RefCell<_>>` makes borrow discipline runtime-checked; callbacks must avoid holding borrows across calls that can re-enter the same object.

## Test and Build Signals
Tests should exercise successful one-time initialization, waiters blocked during `Begun`, waking all waiters on complete, waking one waiter on failure, and vector-clock synchronization between completion and observation. Build coverage is ordinary Miri because this file is not gated on GenMC.
