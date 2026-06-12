# Research: sources/rust/compiler/rustc_middle/src/query/job.rs

## Purpose

This file models active query jobs and the synchronization primitives used when concurrent query evaluation waits for an already-running query. It also provides the waiter extraction used by deadlock/cycle handling.

## Important APIs/data structures

- `QueryJobId` uniquely identifies an active query job.
- `QueryJob<'tcx>` stores the job id, triggering span, parent job, and optional `QueryLatch`.
- `QueryLatch<'tcx>` holds an `Arc<Mutex<Option<Vec<Arc<QueryWaiter<'tcx>>>>>>`.
- `QueryWaiter<'tcx>` stores parent query id, waiting span, a condition variable, and an optional detected `Cycle`.

## Control flow

When a job is waited on, `QueryLatch::wait_on` adds a waiter, marks the thread blocked, releases the jobserver thread, and waits on a condition variable. Completion calls `signal_complete`, which sets the latch, marks waiters unblocked, and notifies them. Cycle detection can remove a specific waiter with `extract_waiter`, populate its cycle, and resume it.

## Dependencies

This module depends on `parking_lot::{Condvar, Mutex}`, `Arc`, `NonZero`, `Span`, `TyCtxt`, `rustc_thread_pool`, and `Cycle` from query plumbing. It interacts with `tcx.jobserver_proxy` while blocking and unblocking threads.

## Integration points

`QueryState` in `query/plumbing.rs` stores `ActiveKeyStatus::Started(QueryJob)`. Query execution machinery creates and tracks jobs, while cycle/deadlock handling consumes waiters through latches. `query/mod.rs` re-exports these types for other query-system modules.

## Risks

Incorrect latch state transitions can deadlock compiler worker threads or wake waiters too early. The jobserver release/acquire pairing is important for parallel compilation throughput. `extract_waiter` assumes the waiter index is valid and the latch is still active.

## Test/build signals

Parallel rustc query execution and cycle-detection tests are the meaningful signals. Single-threaded runs do not exercise much of this path because no concurrent waiters exist.
