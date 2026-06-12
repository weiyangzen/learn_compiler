# Research: sources/rust/compiler/rustc_middle/src/queries.rs

## Purpose

This file is the declarative catalog of `rustc_middle` queries. It feeds `rustc_macros::rustc_queries!` with query names, key types, result types, documentation, descriptions, and modifiers. The macro output becomes the public `TyCtxt` query API, provider function tables, query vtables, per-query arenas, tagged query keys, and incremental-compilation metadata hooks.

## Important APIs/data structures

- `rustc_queries! { ... }` lists hundreds of `query` definitions and a small set of `non_query` dep kinds.
- Each query declaration defines a key, a result type, and modifiers such as `arena_cache`, `cache_on_disk`, `eval_always`, `feedable`, `handle_cycle_error`, `no_hash`, `separate_provide_extern`, `depth_limit`, and `no_force`.
- Generated items include `Providers`, `ExternProviders`, `QueryArenas`, `QueryVTables`, per-query modules, `TaggedQueryKey`, and methods on `TyCtxt`, `TyCtxtAt`, `TyCtxtEnsureOk`, `TyCtxtEnsureDone`, and `TyCtxtEnsureResult`.
- The final `rustc_with_all_queries! { define_callbacks! }` connects this catalog to the callback macro defined in `query/plumbing.rs`.

## Control flow

At compile time, the macro parses each query block. For normal calls, generated `tcx.query_name(key)` delegates through `TyCtxtAt` into `query::inner::query_get_at`, which first checks the in-memory cache and then invokes the query vtable executor if needed. For ensure calls, generated methods route to `query_ensure_ok_or_done` or `query_ensure_result`. Provider functions are not implemented here; other modules fill the generated `Providers` fields during compiler setup.

## Dependencies

This file imports core rustc data types from HIR, MIR, type system, metadata, lint, session, target, and incremental compilation modules because query signatures span the compiler. It depends directly on `rustc_macros::rustc_queries` and on `query::plumbing::{define_callbacks, maybe_into_query_key}`. It also references `describe_as_module` for query descriptions that need module formatting.

## Integration points

The generated `Providers` table is consumed by compiler initialization and by modules that register provider functions. The generated query APIs are used throughout rustc through `TyCtxt`. Query modifiers integrate with the cache types, arena allocation, on-disk cache, dep graph, cycle handling, and local-vs-extern provider dispatch. The `non_query` entries become dep kinds used by incremental compilation for nodes that are not callable queries.

## Risks

Changing a query signature can ripple through provider implementations, cache encoding, stable hashing, and generated APIs. Marking a query `cache_on_disk` without encodable/stably hashable values can break incremental correctness. Misusing `eval_always` or `no_hash` can make queries unnecessarily red or undertracked. `separate_provide_extern` must match provider availability and key locality. `arena_cache` changes the provider/result type relationship and must align with `ArenaCached`.

## Test/build signals

There are no direct tests in this file. Useful signals are successful compilation of `rustc_middle` macro expansion, query provider registration, incremental compilation tests for `cache_on_disk` queries, and cycle/error tests for queries with custom cycle handling. A broad `x test` or stage build would catch most signature and generated-code breakage.
