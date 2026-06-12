# Research: sources/rust/library/alloc/src/collections/btree/map.rs

## Purpose

This file implements the public and crate-internal `BTreeMap` layer for Rust's `alloc` collections B-tree. It owns the map state (`root`, `length`, allocator), exposes stable map operations, provides iterator and range types, connects entry APIs from `map/entry.rs`, and hosts unstable cursor and merge functionality. The implementation wraps lower-level B-tree node navigation, insertion, removal, splitting, and deallocation primitives in safe public APIs while preserving sorted-key, node occupancy, length, and allocator invariants.

The file also includes `#[cfg(test)] mod tests;`, so `map/tests.rs` is the direct behavioral test companion for this implementation.

## Important APIs/Data Structures

- `BTreeMap<K, V, A = Global>` stores `root: Option<Root<K, V>>`, `length: usize`, `alloc: ManuallyDrop<A>`, and a drop-check marker. An empty map may have no root or an empty leaf root.
- Public map APIs include `new`, `new_in`, `clear`, `get`, `get_key_value`, `contains_key`, `get_mut`, `insert`, `try_insert`, `remove`, `remove_entry`, `retain`, `append`, `merge`, `range`, `range_mut`, `entry`, `split_off`, `extract_if`, `into_keys`, `into_values`, `iter`, `iter_mut`, `keys`, `values`, `values_mut`, `len`, and `is_empty`.
- Iterator structures include `Iter`, `IterMut`, `IntoIter`, `Keys`, `Values`, `ValuesMut`, `IntoKeys`, `IntoValues`, `Range`, `RangeMut`, and `ExtractIf`.
- Cursor structures include unstable `Cursor`, `CursorMut`, `CursorMutKey`, plus `UnorderedKeyError`.
- Internal helpers include `extract_if_inner`, `bulk_build_from_sorted_iter`, `IntoIter::dying_next`, `IntoIter::dying_next_back`, and set-specific methods on `BTreeMap<K, SetValZST, A>`.
- Trait implementations cover `Drop`, `Clone`, `UnwindSafe`, `IntoIterator`, iterator traits, `FromIterator`, `Extend`, `Hash`, `Default`, equality/ordering/debug traits, `Index`, and array conversion.

## Control Flow

Lookup APIs borrow the root if present and call `search_tree`, returning either a found key/value handle or `None` on `GoDown`. Mutation APIs use `DormantMutRef` when an API must hold a node handle and later reawaken the map to adjust length, root height, or allocator-owned state. `insert` delegates to `entry`; `try_insert` performs the search directly so it can return an `OccupiedError` carrying both the occupied entry and the uninserted key/value.

Removal flows through `OccupiedEntry::remove_entry` or cursor removal. The lower-level removal reports whether the internal root became empty; callers then call `Root::pop_internal_level` to reduce tree height while updating `length`. `clear` replaces root and length, then drops a temporary map so node deallocation and element drops use the existing allocator without moving the original allocator out.

Iteration is built on `LazyLeafRange` or `LeafRange`. Immutable and mutable full-map iterators keep an explicit remaining `length`; `next` and `next_back` decrement it and use unchecked range stepping only after checking the counter. Owning iteration moves the map into `ManuallyDrop`, takes the allocator, converts the root into a dying range, and deallocates nodes progressively as items are consumed or dropped.

Range APIs call `range_search` on the root or return an empty `LeafRange`. `ExtractIf` starts at the range lower bound and checks only the upper bound while walking. When the predicate returns true, it removes the current key/value, updates the map length through a borrowed length pointer, tracks the next leaf edge, and repairs root height if needed.

`append` replaces the other map with a new empty map using this map's allocator, then calls `merge` with a conflict function that takes the other value. `merge` special-cases empty inputs, consumes the other map in order, uses a mutable lower-bound cursor to find the insertion/conflict point, removes conflicting self entries before invoking the conflict closure, and reinserts with unchecked cursor insertion once local ordering is already established.

Cursor construction searches for lower or upper bound leaf edges. Immutable cursors walk by moving a gap handle over adjacent key/value handles. Mutable cursors wrap `CursorMutKey`; safe insertion checks neighboring keys before calling unchecked insertion, while unchecked insertion recursively inserts into the current edge and creates a new root when splits propagate upward.

## Dependencies

- Core traits and utilities: `Borrow`, `Ordering`, `Error`, `Debug`, `Hash`, `Hasher`, `FusedIterator`, `TrustedLen`, `PhantomData`, `ManuallyDrop`, `Bound`, `Index`, `RangeBounds`, and pointer/memory helpers.
- B-tree internals: `DormantMutRef`, `DedupSortedIter`, `LazyLeafRange`, `LeafRange`, `Root`, `NodeRef`, `Handle`, node marker types, `ForceResult`, `SearchBound`, `SearchResult`, and `SetValZST`.
- Allocator support: `crate::alloc::{Allocator, Global}` and `crate::vec::Vec`.
- Local module dependency: `mod entry`, with public re-exports of `Entry`, `OccupiedEntry`, `OccupiedError`, and `VacantEntry`.

## Integration Points

- `BTreeSet` relies on the `BTreeMap<K, SetValZST, A>` impl for set-like replacement and get-or-insert behavior.
- `entry.rs` depends on `BTreeMap` fields and node handles for vacancy insertion, occupied mutation, and removal.
- Lower-level modules `node`, `navigate`, `search`, `split`, `remove`, and `fix` provide the actual tree topology operations used through `Root`, `NodeRef`, `Handle`, and range abstractions.
- `DedupSortedIter` and `Root::bulk_push` are used by `FromIterator`, array conversion, and bulk construction from sorted input.
- `merge` and `append` integrate with cursor APIs; any change to cursor ordering or insertion semantics affects merge correctness.
- The public API surface is versioned with `#[stable]` and `#[unstable]` attributes, making compatibility and feature gating part of the integration contract.

## Risks

- Unsafe handle manipulation is central to insertion, removal, cursor walking, owning iteration, and mutable references. Bugs can invalidate node handles, violate aliasing assumptions, or corrupt length/root state.
- `DormantMutRef` is used to temporarily hide mutable access to the map/root while node handles exist. Reawakening at the wrong time would risk aliasing or stale handles.
- Panic safety is subtle in `Drop`, `IntoIter`, `clear`, `clone`, `extract_if`, and `merge` conflict handling. The code often removes an entry before calling user code so the tree remains structurally valid if user code panics.
- Logic errors in key ordering are explicitly contained but can still produce panics, leaks, incorrect results, or non-termination within the map.
- `merge` uses cursor-local linear advancement and unchecked insertion after comparisons. Incorrect cursor position or comparison assumptions can break sorted-order invariants.
- Allocator cloning and `ManuallyDrop` ordering are significant; changing drop order may invalidate custom allocator behavior.
- Unstable cursor APIs permit mutable-key access through `CursorMutKey`; callers must preserve sorted uniqueness, and the implementation must keep safe cursor wrappers from exposing key mutation accidentally.

## Test/Build Signals

- Unit tests are included from `map/tests.rs` under `#[cfg(test)]`.
- Relevant test signals include invariant checks after insertion/removal, range and range panic tests, retain/extract-if tests, entry tests, first/last/pop APIs, append/merge/split-off stress cases, drop/panic leak tests, cursor tests, borrowed-key lookup tests, zero-sized type behavior, and Send/Sync/covariance compile checks.
- Feature gates in this file indicate build-surface coverage needs for `allocator_api`, `btreemap_alloc`, `map_try_insert`, `btree_merge`, `btree_extract_if`, and `btree_cursors`.
- No build was run as part of this research pass; conclusions are based on the listed source files only.
