# Research: sources/rust/compiler/rustc_query_impl/src/profiling_support.rs

## Purpose

`profiling_support.rs` maps query invocation IDs to self-profile strings after query execution. It allocates compact event names for query cache entries, with special handling for `DefId`-like keys to avoid excessive debug-string duplication.

## Important APIs and Data Structures

- `QueryKeyStringCache` caches `DefId -> StringId` mappings.
- `QueryKeyStringBuilder` builds profiler strings using `TyCtxt` definition paths.
- `IntoSelfProfilingString` provides a default debug-based conversion.
- `SpecIntoSelfProfilingString` specializes conversion for `DefId`, `CrateNum`, `DefIndex`, `LocalDefId`, and pairs of specialized keys.
- `alloc_self_profile_query_strings()` is the public hook that walks all query vtables.
- `alloc_self_profile_query_strings_inner()` maps each query cache entry's dep-node index to an event string.

## Control Flow

When profiling is disabled, the hook returns immediately. Otherwise it creates a string cache and visits every query vtable. If query-key recording is enabled, it snapshots each query cache's keys and dep-node indices, releases cache locks, builds key strings, combines them with the query name, and records the mapping. If key recording is disabled, it maps all invocation IDs for a query to the query-name-only event string.

## Dependencies

The file depends on `measureme` string components, `SelfProfiler`, `QueryCache`, `QueryVTable`, `TyCtxt`, HIR definition IDs and path data, `FxHashMap`, and the generated `for_each_query_vtable!` macro.

## Integration Points

`lib.rs` installs `alloc_self_profile_query_strings()` into provider hooks. Query execution records provider/cache-hit timings using dep-node indexes that later become query invocation IDs; this file supplies the final string mapping consumed by self-profile output tools.

## Risks

String construction can invoke queries, so cache entries are copied before formatting to avoid holding locks. Specialized trait behavior relies on `min_specialization`. Missing specializations for common key shapes can increase profile size and overhead. Entries created while strings are being allocated may be omitted, which is accepted by the implementation.

## Test and Build Signals

Signals include self-profile runs with and without query-key recording, valid event mappings for cache hits and provider executions, no deadlocks while allocating query key strings, and build coverage for the specialization-based trait impls.
