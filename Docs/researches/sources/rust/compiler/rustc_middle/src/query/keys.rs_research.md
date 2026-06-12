# Research: sources/rust/compiler/rustc_middle/src/query/keys.rs

## Purpose

This file defines which Rust types are legal query keys, which cache implementation each key uses by default, how to derive diagnostic spans for query keys, and how local/extern key dispatch is determined for selected keys.

## Important APIs/data structures

- `LocalCrate` is a marker for local-crate-only `CrateNum` queries.
- `QueryKeyBounds` requires copyable, debug, equality, hash, and stable-hash behavior.
- `QueryKey` defines `Cache<V>`, `default_span`, and optional `key_as_def_id`.
- `AsLocalQueryKey` converts keys that may name local or external items into provider-local keys.
- Many `QueryKey` implementations cover unit, crate IDs, owner/local/def IDs, type-system inputs, canonical trait goals, MIR global IDs, symbols, tuples, and layout/type-checking inputs.
- `def_id_of_type` extracts a representative `DefId` from complex type keys for span selection.

## Control flow

Generated query cache aliases ask the key type for its `Cache<V>`. Query cycle diagnostics call `QueryKey::default_span` through `TaggedQueryKey::default_span`. Queries with `separate_provide_extern` use `AsLocalQueryKey::as_local_key` to decide whether to call local or external providers. Type keys recursively inspect nested types to find a useful definition span.

## Dependencies

The module depends on HIR and span IDs, stable hashing, cache types from `query/caches.rs`, type-system values, MIR interpretation IDs, trait query inputs, mono collection mode, and `DepNodeIndex`.

## Integration points

`query/caches.rs` provides the cache types referenced by `QueryKey::Cache`. `query/plumbing.rs` requires `QueryKey` for generated per-query modules and uses `AsLocalQueryKey` for separate providers. `queries.rs` query key choices must have corresponding `QueryKey` implementations.

## Risks

Missing key impls produce compile failures for new queries. Poor `default_span` implementations degrade cycle diagnostics. Choosing a dense cache for sparse keys can waste memory, while using a hash cache for dense local IDs can hurt performance. `def_id_of_type_cached` must avoid unbounded recursion on nested tuple-like types, hence the visited set.

## Test/build signals

Compiler build catches illegal query key types. Cycle diagnostics, local-vs-extern provider dispatch, and performance-sensitive query workloads are the main behavioral signals. Incremental correctness depends on key `StableHash` behavior supplied by the key types.
