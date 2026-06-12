# Research: sources/rust/compiler/rustc_query_impl/src/query_impl.rs

## Purpose

`query_impl.rs` macro-generates one module and one `QueryVTable` constructor per compiler query. It bridges query declarations from `rustc_middle` to this crate's execution engine, provider dispatch, disk-cache policy, cycle handlers, hashing, value formatting, and vtable iteration.

## Important APIs and Data Structures

- `define_queries!` is expanded by `rustc_middle::queries::rustc_with_all_queries!`.
- Per-query modules contain incremental and non-incremental `__rust_end_short_backtrace()` wrappers.
- Per-query `invoke_provider_fn::__rust_begin_short_backtrace()` dispatches to local or external providers and erases the provided value.
- `will_cache_on_disk_for_key()` implements each query's cache-on-disk policy.
- `make_query_vtable()` constructs the `QueryVTable` for one query.
- `VTableGetter` implements `GetQueryVTable` for generic per-query code.
- `make_query_vtables()` builds the full `QueryVTables` struct.
- `for_each_query_vtable!` iterates all vtables or only cache-on-disk vtables.

## Control Flow

The macro receives query metadata flags such as `cache_on_disk`, `eval_always`, `feedable`, `handle_cycle_error`, `no_hash`, and `separate_provide_extern`. For each query it emits wrappers that call `execution.rs`, provider invocation functions that choose local versus external providers when needed, disk-load closures for cacheable queries, optional custom cycle handlers, stable-hash functions unless disabled, and the final vtable. The `incremental` argument selects the stored execution function.

## Dependencies

The file depends on generated query declarations and typed cache/key/value aliases from `rustc_middle::queries`, erased query values, `QueryVTable`, `QueryMode`, `TaggedQueryKey`, `AsLocalQueryKey`, `TyCtxt`, and local modules `execution`, `plumbing`, and `handle_cycle_error`.

## Integration Points

`lib.rs` calls `make_query_vtables()` during query-system construction. `execution.rs`, `plumbing.rs`, and `profiling_support.rs` use `for_each_query_vtable!` for type-erased operations over heterogeneous query caches. Query-specific cycle handlers are resolved by naming convention into `handle_cycle_error.rs`.

## Risks

This macro is the central contract between query declarations and runtime behavior; a flag mismatch can affect disk caching, hashing, cycle recovery, or provider selection for every query using that modifier. The short-backtrace wrapper names are intentionally shaped for diagnostics. Cache-on-disk plus external-provider queries only cache local keys, and changing that policy affects incremental correctness.

## Test and Build Signals

Signals include successful expansion and type checking for all queries, incremental and non-incremental query execution tests, short ICE/backtrace tests, disk-cache query tests, custom cycle handler tests, and debug tracing builds that exercise per-query spans.
