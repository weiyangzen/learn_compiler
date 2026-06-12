# Research: sources/rust/compiler/rustc_data_structures/src/union_find.rs

## Purpose

`union_find.rs` implements a dense-index disjoint-set forest for efficiently tracking equivalence classes of compiler indices.

## Important APIs/Data Structures

`UnionFind<Key: Idx>` stores an `IndexVec<Key, UnionFindEntry<Key>>`. Each entry has a `parent` key and a `rank`. Public APIs are `new`, `find`, `unify`, and `snapshot`.

## Control Flow

`new` initializes every key as its own root with rank zero. `find` walks parent links until a self-parent root and performs path compression by updating each visited node to its grandparent. `unify` finds both roots, returns early if they match, otherwise attaches the lower-rank root under the higher-rank root and increments rank on ties. `snapshot` calls `find` for every index to return a direct key-to-root map.

## Dependencies

The module depends on `rustc_index::{Idx, IndexVec}`, `std::cmp::Ordering`, and `std::mem` for root swapping.

## Integration Points

This utility integrates wherever rustc needs union-find over dense compiler keys rather than hash-map-backed keys. The `Idx` bound keeps storage compact and index-safe.

## Risks

`find` mutates for compression, so callers need mutable access even for lookup. The structure assumes keys are in the initialized `0..num_keys` range; invalid indices would panic through `IndexVec`.

## Test/Build Signals

The paired tests check initial singleton sets and transitive unification. Additional useful tests would cover `snapshot`, repeated `unify`, rank tie behavior, and boundary sizes.
