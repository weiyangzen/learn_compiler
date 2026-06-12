# Research: sources/rust/compiler/rustc_query_impl/src/job.rs

## Purpose

`job.rs` models active query jobs for diagnostics and deadlock recovery. It builds maps from job IDs to query metadata, finds query cycles across parent and latch wait edges, wakes blocked waiters to break deadlocks, prints query stacks during panics, and constructs generic cycle diagnostics.

## Important APIs and Data Structures

- `QueryJobMap` stores `QueryJobId -> QueryJobInfo`.
- `QueryJobInfo` pairs a `TaggedQueryKey` with the runtime `QueryJob`.
- `find_cycle_in_stack()` handles direct same-thread query recursion.
- `find_dep_kind_root()` finds repeated query-method depth for overflow diagnostics.
- `AbstractedWaiter` unifies parent-stack waiters and latch waiters.
- `break_query_cycle()` finds a cycle in the active job graph and resumes one blocked waiter with a stored `Cycle`.
- `print_query_stack()` emits active query stack frames during panic handling.
- `create_cycle_error()` converts a `Cycle` into structured diagnostic data.

## Control Flow

Active jobs are collected by `execution.rs` and inserted into `QueryJobMap`. For direct recursion, `find_cycle_in_stack()` walks the current job's parent chain until it reaches the waited-on job. For parallel deadlocks, `break_query_cycle()` runs DFS from active jobs, following both parent and latch-waiter edges. Once a cycle is found, `process_cycle()` rotates it to a useful entry point, stores it in a resumable waiter, marks a worker unblocked, and notifies the waiter's condvar.

## Dependencies

The file depends on `rustc_middle::query` job, latch, waiter, cycle, and stack-frame types; `TaggedQueryKey` descriptions/spans; diagnostic contexts; `CollectActiveJobsKind` and `collect_active_query_jobs()` from the crate root; thread-pool unblock notifications; and generated diagnostic structs from `error`.

## Integration Points

`execution.rs` calls `find_cycle_in_stack()` and `create_cycle_error()` when query execution encounters recursion. The compiler's deadlock handling calls `break_query_cycle()` with a full active job map. Panic hooks use `print_query_stack()` to display current query context. `plumbing.rs` uses `find_dep_kind_root()` for recursion-depth overflow messages.

## Risks

Cycle recovery requires a complete active-job map; missing shard data can make deadlock breaking fail. Waiter index extraction assumes the latch waiters list has not changed between cycle discovery and extraction. Cycle rotation affects diagnostic clarity and must preserve the true dependency order. Panic-time stack printing intentionally tolerates partial maps, so missing frames are possible.

## Test and Build Signals

Signals include parallel query deadlock tests, cycle diagnostics with meaningful stack order, panic query-stack output, recursion-limit overflow diagnostics, and stress tests where blocked worker threads are marked/unmarked correctly.
