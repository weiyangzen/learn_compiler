# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/op_queue.rs

## Purpose

`op_queue.rs` provides single-operation queueing for long-running tasks where rust-analyzer wants at most one operation in flight and at most one pending replacement request. It is used for reload-style workflows such as fetching workspaces, build data, proc macros, and cache priming.

## Important APIs/Data Structures

- `Cause` is a `String` describing why an operation was requested.
- `OpQueue<Args, Output>` stores `op_requested: Option<(Cause, Args)>`, `op_in_progress: bool`, and `last_op_result: Option<Output>`.
- `request_op(reason, args)` records or replaces the pending operation request.
- `should_start_op()` starts the pending operation only if no operation is already in progress, marks it in progress, and returns the cause/args.
- `op_completed(result)` marks the in-flight operation complete and records its result.
- `last_op_result`, `op_in_progress`, and `op_requested` expose queue state.

## Control Flow

Callers request work with `request_op`. On later main-loop turns, they call `should_start_op`; if another operation is in progress it returns `None`, otherwise it consumes the pending request and flips `op_in_progress` to true. When the background task reports completion, the main loop calls `op_completed`, making the queue eligible to start the next pending request and exposing the result through `last_op_result`.

Because `request_op` overwrites `op_requested`, repeated requests coalesce into the most recent pending operation while preserving the currently running operation.

## Dependencies

This file is standalone except for `std::fmt::Debug` bound on `Args` in the implementation block. It does not spawn tasks itself; it only models state transitions.

## Integration Points

`main_loop.rs` and `reload.rs` use `OpQueue` instances stored in `GlobalState` to serialize workspace fetches, build-data fetches, proc-macro loading, and cache priming. `last_op_result` is read by status generation, workspace switching, quiescence decisions, and follow-up fetch/proc-macro decisions.

## Risks

`op_completed` asserts that an operation is in progress. Calling it out of order will panic. Forgetting to call it leaves the queue permanently blocked.

Pending requests are single-slot and overwritten. This is correct for coalesced reload work but would lose information for operations where every request must run.

`last_op_result` remains available after later requests are enqueued or while a new operation is running. Callers must ensure the result belongs to the generation they intend to inspect.

## Test/Build Signals

There are no in-file tests. Behavioral coverage should come from reload and main-loop integration tests that verify coalescing, no concurrent fetches, completion unblocks later work, and status/quiescence transitions after operation completion.
