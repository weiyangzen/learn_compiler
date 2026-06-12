# Research: sources/rust/compiler/rustc_middle/src/query/mod.rs

## Purpose

This file is the public facade for the `rustc_middle::query` module. It re-exports the central query-system types and declares the query submodules.

## Important APIs/data structures

- Re-exports include cache types, `IntoQueryKey`, job/latch types, key traits, `QuerySystem`, `QueryVTable`, `TaggedQueryKey` helpers, ensure wrappers, and generated `Providers`.
- Submodules include `arena_cached`, `caches`, `erase`, `inner`, `into_query_key`, `job`, `keys`, `modifiers`, `on_disk_cache`, `plumbing`, and `stack`.
- `describe_as_module` formats a local definition as either the top-level module or a named module path.

## Control flow

This file has little runtime control flow. It primarily shapes module visibility and provides `describe_as_module`, which converts an input local definition into a user-facing string using `TyCtxt::def_path_str` when needed.

## Dependencies

It depends on `LocalDefId`, generated `Providers` from `crate::queries`, and `TyCtxt`. The re-exports depend on the declared submodules and keep downstream imports stable.

## Integration points

Most compiler code imports query APIs through this module rather than individual submodules. `queries.rs` uses `describe_as_module` in query descriptions. Provider registration modules commonly refer to `crate::query::Providers`.

## Risks

Changing visibility or re-exports can break many downstream imports. Moving `Providers` or wrapper types without preserving the facade would cause broad compile errors. `describe_as_module` assumes its input is convertible to `LocalDefId`.

## Test/build signals

The main signal is a successful `rustc_middle` build. Any re-export breakage should appear as compile errors across rustc modules.
