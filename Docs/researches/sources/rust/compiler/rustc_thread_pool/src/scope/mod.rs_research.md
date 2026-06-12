# Research: sources/rust/compiler/rustc_thread_pool/src/scope/mod.rs

## Purpose
Implements fork-join scopes and FIFO scopes, allowing users to spawn any number of non-`'static` tasks that complete before the scope returns.

## Important APIs/Data Structures
Public types and functions are `Scope`, `ScopeFifo`, `scope`, `scope_fifo`, `in_place_scope`, and `in_place_scope_fifo`. `ScopeBase` holds the registry, first panic pointer, `CountLatch`, pending job IDs, owner worker index, lifetime marker, and TLV. `ScopePtr` safely packages raw scope pointers for jobs that are guaranteed to finish before scope end.

## Control Flow
`scope` and `scope_fifo` enter a worker and create a scope with an owner. In-place variants run the body on the caller thread and only spawn work into the pool. `spawn`/`spawn_fifo` allocate `HeapJob`s, increment the count latch, mark jobs pending, and inject or push them. Broadcast spawns use `ArcJob` and per-worker injection. `ScopeBase::complete` runs the body as a job, waits until all counted jobs finish, restores TLV, propagates the first panic, and returns the body result.

## Dependencies
Depends on `BroadcastContext`, job types, latches, `Registry`, `WorkerThread`, TLV, unwind, `HashSet` for pending jobs, and atomics/mutexes for panic and pending tracking.

## Integration Points
Re-exported from `lib.rs` and used by `ThreadPool` scope methods. Integrates with registry queues, broadcast queues, job execution, latches, and compile-fail lifetime tests.

## Risks
Scope safety relies on all jobs completing before borrowed data can be dropped. Raw scope pointers and unsafe job refs must not escape the scope. Pending job tracking is needed so the owner can execute its own jobs while waiting. Panic storage races intentionally keep the first observed panic and drop later ones.

## Test/Build Signals
`scope/tests.rs` covers empty/result scopes, nested spawn, tree updates, stack growth, panic propagation, static and mixed lifetimes, FIFO/LIFO order expectations, and scoped broadcast. Compile-fail tests cover too-short borrows.
