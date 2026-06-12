# Research: sources/rust/compiler/rustc_middle/src/query/caches.rs

## Purpose

This file defines the in-memory cache abstraction used by queries and the main cache implementations selected by query key type. Query results are stored with their `DepNodeIndex` so cache hits can also update profiling and dep-graph read state.

## Important APIs/data structures

- `QueryCache` requires `lookup`, `complete`, `for_each`, and `len`.
- `DefaultCache<K, V>` uses `ShardedHashMap<K, (V, DepNodeIndex)>` for general keys.
- `SingleCache<V>` uses `OnceLock<(V, DepNodeIndex)>` for unit-key queries.
- `DefIdCache<V>` uses a dense `VecCache` for local `DefId`s and `DefaultCache` for foreign `DefId`s.
- `VecCache<K, V, DepNodeIndex>` is re-exported and adapted as a `QueryCache`.

## Control flow

Generated query accessors call `lookup` before executing providers. When a query completes or is fed, the query machinery calls `complete` with the key, erased value, and dep-node index. Iteration through `for_each` supports serialization or diagnostics that need all cached values.

## Dependencies

This module depends on `rustc_data_structures` for sharded maps and `VecCache`, `rustc_hir::def_id::LOCAL_CRATE`, `rustc_index::Idx`, `rustc_span::def_id::{DefId, DefIndex}`, and `DepNodeIndex`. It uses `QueryKey` to constrain legal keys.

## Integration points

`query/keys.rs` associates key types with cache implementations through `QueryKey::Cache`. `query/inner.rs` uses the trait generically for cache hits and feeding. Macro-generated per-query `Cache<'tcx>` aliases combine a key's selected cache with erased query values.

## Risks

`complete` assumes unique insertion for `DefaultCache`, so duplicate completion would signal deeper query-system misuse. `SingleCache::complete` ignores a failed `set`, relying on single-value semantics. `DefIdCache::for_each` synthesizes local `DefId`s during dense iteration, so consistency with `LOCAL_CRATE` and `DefIndex` is important.

## Test/build signals

Cache behavior is covered indirectly by any successful query execution, repeated query calls, and incremental compilation. Profiling and dep-graph read behavior on cache hits should be validated by query-system tests rather than standalone unit tests in this file.
