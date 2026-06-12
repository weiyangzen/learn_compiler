# Research: sources/rust/src/tools/miri/src/borrow_tracker/tree_borrows/unimap.rs

## Purpose
This file implements `UniMap`, a two-part mapping optimized for Tree Borrows. A slower key-to-index map assigns stable compact `UniIndex` values, while one or more fast index-to-value maps store per-key data densely.

## Important APIs/data structures
`UniIndex` is a small `u32` wrapper used as the bridge between maps. `UniKeyMap<K>` owns an `FxHashMap<K, u32>` plus a `deassigned` free-list for reusable indices. `UniValMap<V>` owns `Vec<Option<V>>` for dense indexed storage. `UniEntry` provides an entry-like API for lazily creating a value at an index.

## Control flow
`UniKeyMap::insert` reuses an index from `deassigned` or allocates the next contiguous index, then panics if the key already exists. `get_or_insert` is the non-panicking insertion path for existing keys. `remove` returns an index to the free-list and relies on callers to remove the corresponding value from every `UniValMap`. `UniValMap` extends its vector with `None` before insertion or entry access and treats missing/out-of-bounds slots as absent values.

## Dependencies
The implementation uses `rustc_data_structures::fx::FxHashMap` and `crate::helpers::ToUsize` for index conversion. It is otherwise standalone and generic over keys and values.

## Integration points
Tree Borrows uses a `UniKeyMap<BorTag>` with several `UniValMap` instances to share one tag-index assignment across node metadata and per-location state. This avoids repeated hash lookup when all per-location maps mostly share the same key set.

## Risks
The main invariant is that all value maps must be cleaned when a key index is removed; otherwise a newly assigned key can inherit a stale value at a reused index. Equality for `UniValMap` deliberately ignores trailing `None` values, which is correct for logical map equality but can hide representation differences. Index allocation is limited to `u32`.

## Test/build signals
The module contains unit tests for vector extension and consistency against a standard `FxHashMap` under small and pseudo-random workloads. Additional signals come from Tree Borrows tests that exercise tag creation, removal, and per-location state comparison.
