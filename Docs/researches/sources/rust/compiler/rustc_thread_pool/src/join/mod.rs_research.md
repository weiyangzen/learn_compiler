# Research: sources/rust/compiler/rustc_thread_pool/src/join/mod.rs

## Purpose
Implements `join` and `join_context`, the low-overhead fork-join primitives that run two closures potentially in parallel using work stealing.

## Important APIs/Data Structures
Public APIs are `join<A, B, RA, RB>` and `join_context<A, B, RA, RB>`. `FnContext` reports whether a closure migrated to another thread. Internally the second closure is represented as a `StackJob` guarded by a `SpinLatch` and an `AtomicBool` tracking whether job B started.

## Control Flow
`join` adapts closures to ignore `FnContext` and delegates to `join_context`. `join_context` enters a worker through `registry::in_worker`, creates a stack job for closure B, pushes it to the worker deque, runs closure A inline, then waits for job B. If B was not stolen, the waiting worker can run it inline; if stolen, it waits while participating in work as needed. Panics are captured so both closures run, then panic A takes priority when propagating.

## Dependencies
Depends on `StackJob`, `SpinLatch`, `registry::in_worker`, TLV management, `FnContext`, atomics, and unwind helpers.

## Integration Points
Re-exported from `lib.rs`, used by `ThreadPool::join`, and relied on by higher-level parallel algorithms. It integrates with `registry` worker queues and latches for work-stealing scheduling.

## Risks
Stack job lifetime and exactly-once execution are critical. Panic ordering must preserve documented behavior. TLV restoration is needed after waiting because the worker may execute unrelated jobs. Blocking or mutually dependent closures can deadlock, as documented.

## Test/Build Signals
`join/tests.rs` validates quicksort, pool installation, panic propagation, context migration, and repeated joins. Compile-fail quicksort and `Rc` tests validate type-system safety for mutable borrows and `Send` bounds.
