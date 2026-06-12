# Research: sources/rust/library/std/src/sys/sync/once/queue.rs

## Purpose
`once/queue.rs` implements one-time initialization using a single atomic state word that can also point to a lock-free waiter queue. It targets threaded platforms where the futex once backend is not selected.

## Important APIs/Data Structures
- `Once { state_and_queue: Atomic<*mut ()> }`.
- `OnceState { poisoned, set_state_on_drop_to }`.
- State constants `INCOMPLETE`, `POISONED`, `RUNNING`, and `COMPLETE` occupy the low two bits; the rest may hold a waiter queue pointer.
- `Waiter { thread, signaled, next }` is a stack node for a waiting thread.
- `WaiterQueue` wakes all nodes when dropped.
- Helpers `to_queue()` and `to_state()` decode the atomic word.

## Control Flow
`call()` tries to CAS an incomplete or poisoned once into `RUNNING`. The initializer runs under a `WaiterQueue` guard so completion or panic publishes the final state and unparks waiters. Other callers build a stack `Waiter`, push it onto the queue encoded in `state_and_queue`, park the current thread, and retry when signaled.

## Dependencies
- `crate::thread::{self, Thread}` for parker-independent thread handles and unparking.
- Atomic pointer/boolean operations with acquire/release ordering.
- `crate::sync::once::OnceExclusiveState` and public `crate::sync` wrapper types.

## Integration Points
- Selected by `once/mod.rs` for Windows, Unix, SGX, SOLID, and Xous targets where futex once is not used.
- Underpins public once abstractions on those platforms.

## Risks
- Pointer tagging requires waiter alignment and correct low-bit masking.
- Waiter nodes live on waiting thread stacks and must be signaled before the stack frame exits.
- Poisoning and completion must be published with release ordering so initialized data is visible to waiters.

## Test/Build Signals
- Concurrency tests should cover many waiters racing with completion and panic.
- Miri or sanitizer runs are useful for stack-node lifetime and pointer-tag invariants.
