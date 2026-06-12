# Research: sources/rust/compiler/rustc_query_impl/src/execution.rs

## Purpose

`execution.rs` is the core query execution engine for `rustc_query_impl`. It starts query jobs, coordinates in-memory cache lookup, active-job registration, parallel waiting, cycle detection, non-incremental execution, incremental green-node reuse, disk-cache loading, and `ensure_*` fast paths.

## Important APIs and Data Structures

- `CollectActiveJobsKind` selects full, no-contention, or best-effort active query collection.
- `collect_active_query_jobs()` iterates all query vtables and builds a `QueryJobMap`.
- `ActiveJobGuard` owns responsibility for removing an active query entry, completing the cache, signaling waiters, or poisoning the key during unwinding.
- `execute_query_non_incr_inner()` and `execute_query_incr_inner()` are called from macro-generated query vtables.
- `force_query_dep_node()` forces an incremental dep node by recovering the query key.
- Internal helpers include `try_execute_query()`, `wait_for_query()`, `find_and_handle_cycle()`, `execute_job_non_incr()`, `execute_job_incr()`, `load_from_disk_or_invoke_provider_green()`, `ensure_can_skip_execution()`, and `check_feedable_consistency()`.

## Control Flow

The common path computes a shard hash for the query key, locks the active-query shard, and checks for races with cache completion in parallel mode. If the key is vacant, it allocates a new `QueryJobId`, records a `QueryJob`, drops the lock, enters the provider through `start_query()`, and completes through `ActiveJobGuard`.

If the key is already active, parallel mode waits on the job latch and then reads the cache; single-threaded mode treats this as a direct query cycle and constructs a cycle error. Incremental execution first constructs a `DepNode`, tries green marking for non-`eval_always` queries, then loads from disk or recomputes under dep-graph bookkeeping. `QueryMode::Ensure` can skip execution for green nodes when the requested guarantee is satisfied.

## Dependencies

This file depends on `rustc_middle::query` types for caches, vtables, latches, active statuses, and query modes; `rustc_middle::dep_graph` for dep nodes and serialized indexes; TLS helpers from `plumbing`; cycle formatting from `job` and `handle_cycle_error`; `for_each_query_vtable!` from `query_impl`; stack growth protection; profiler hooks; and the incremental ICH verifier.

## Integration Points

Generated query vtables in `query_impl.rs` call the public inner execution functions. `plumbing.rs` supplies job IDs, current-job TLS, and disk-cache probes. `job.rs` consumes active job maps for cycle detection and panic stack printing. The dep-graph vtables use `force_query_dep_node()` to force query-backed dependency nodes.

## Risks

The active-state shard lock and cache lookup ordering are concurrency-sensitive; reordering can allow duplicate execution or missed poisoning. `ActiveJobGuard` must always signal waiters, including panic paths. Green-node reuse depends on stable hashing, disk-cache eligibility, and correct dep-graph reads. Feedable query consistency checks assume hashable values except for deliberate `no_hash` cases. Nested cycle handling must avoid recursively triggering cycle diagnostics forever.

## Test and Build Signals

Signals include successful compiler bootstrap/check for both incremental and non-incremental modes, parallel query stress tests without deadlock, query cycle diagnostics, `-Zincremental-verify-ich` runs, disk-cache loading tests, `ensure_ok`/`ensure_done` behavior, and debug assertion coverage for query key/result fingerprinting.
