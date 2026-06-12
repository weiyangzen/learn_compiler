# Research: sources/rust/library/alloc/src/collections/btree/map/entry.rs

## Purpose

This file implements the `BTreeMap` entry API: a borrowed view into either an occupied key/value slot or a vacant insertion point. It lets callers perform in-place initialization, mutation, replacement, removal, and key inspection without doing multiple tree searches. It is tightly coupled to `map.rs` and the lower-level node handle model because entries store handles into the B-tree plus a dormant reference back to the owning map.

## Important APIs/Data Structures

- `Entry<'a, K, V, A>` is an enum with `Vacant(VacantEntry)` and `Occupied(OccupiedEntry)` variants.
- `VacantEntry<'a, K, V, A>` stores the pending key, an optional leaf-edge insertion handle, a dormant mutable reference to the map, a cloned allocator, and an invariant lifetime marker.
- `OccupiedEntry<'a, K, V, A>` stores a key/value handle, a dormant mutable map reference, a cloned allocator, and an invariant lifetime marker.
- `OccupiedError<'a, K, V, A>` is returned by unstable `BTreeMap::try_insert` and carries the occupied entry plus the uninserted key/value.
- `Entry` methods include `or_insert`, `or_insert_with`, `or_insert_with_key`, `key`, `and_modify`, `insert_entry`, and `or_default`.
- `VacantEntry` methods include `key`, `into_key`, `insert`, and `insert_entry`.
- `OccupiedEntry` methods include `key`, crate-visible `into_key`, `remove_entry`, `get`, `get_mut`, `into_mut`, `insert`, `remove`, and `remove_kv`.

## Control Flow

`BTreeMap::entry` in `map.rs` constructs these objects after searching the tree. When the map has no root, a vacant entry receives `handle: None`; otherwise a vacant entry receives the leaf edge returned by `search_tree`, and an occupied entry receives the found key/value handle.

`Entry::or_insert`, `or_insert_with`, `or_insert_with_key`, and `or_default` branch on the enum. Occupied entries simply expose the existing mutable value via `into_mut`; vacant entries compute or receive a default and call `VacantEntry::insert`.

`VacantEntry::insert_entry` is the core insertion path. If `handle` is `None`, it reborrows the dormant map, creates a new leaf root with the saved allocator, pushes the key/value into that root, and captures the resulting handle. If a handle exists, it calls `insert_recursing`; if insertion splits up to the root, the closure reborrows the map and pushes a new internal level. After insertion, it reborrows the map to increment `length` and returns an `OccupiedEntry` at the inserted slot.

Occupied value replacement is a direct `mem::replace` on the value reference. Occupied removal calls `remove_kv_tracking`, decrements the map length after awakening the dormant map, and pops an empty internal root level when removal reports that the root was emptied.

## Dependencies

- Uses `core::fmt`, `core::marker::PhantomData`, and `core::mem`.
- Depends on `DormantMutRef` for safe delayed access to the owning map while node handles are live.
- Depends on `Handle`, `NodeRef`, and node marker types for leaf-edge and key/value positions.
- Depends on `super::BTreeMap` fields and allocator handling.
- Uses `crate::alloc::{Allocator, Global}` for generic allocator support.

## Integration Points

- `map.rs` re-exports `Entry`, `OccupiedEntry`, `OccupiedError`, and `VacantEntry` as the public `btree_map` entry API.
- `BTreeMap::insert`, `try_insert`, `remove_entry`, `first_entry`, `last_entry`, and set-specific map helpers either construct or consume these entry types.
- Lower-level node insertion/removal contracts are exposed here as safe map-level behavior: entry insertion must update length exactly once, create roots as needed, and preserve handles across root splits.
- Stable feature attributes make these methods part of the standard library compatibility surface; recent additions include `insert_entry`.

## Risks

- The file relies on unsafe reborrowing through `DormantMutRef` during insertion and removal. Incorrect reborrow timing could alias map access with active node handles.
- Length maintenance is manual. Missing or duplicate length updates would affect all public size-dependent behavior and iterator size hints.
- Root split and root-height shrink paths depend on handles remaining valid across root-level changes.
- `VacantEntry::into_key` must not mutate or allocate; tests assert that observing a vacant entry without inserting does not allocate a root for an unallocated empty map.
- `OccupiedEntry::into_mut` returns a long-lived mutable value reference; lifetime and marker invariance are important to prevent unsound covariance.
- Panic safety depends on lower-level removal/insertion primitives and on not awakening the map in ways that leave partially updated state.

## Test/Build Signals

- `map/tests.rs` covers entry insertion, occupied mutation, removal, vacant key observation, occupied key observation, `try_insert` error contents, first/last entry mutation/removal, and no-insert vacant behavior.
- Compile-only tests in `map/tests.rs` check Send/Sync behavior of entry-related types and that non-`Ord` maps can use APIs that should not require ordering.
- The entry API is built as part of the `alloc` B-tree module and is included from `map.rs` via `mod entry`.
- No build was run as part of this research pass; conclusions are based on the listed source files only.
