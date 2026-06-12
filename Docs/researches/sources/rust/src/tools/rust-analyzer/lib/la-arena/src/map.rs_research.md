# Research: sources/rust/src/tools/rust-analyzer/lib/la-arena/src/map.rs

## Purpose
This file implements `ArenaMap`, a sparse side table keyed by `la-arena` typed indices. It stores optional values in a vector indexed by raw arena slot, making lookup O(1) with space proportional to the highest inserted index.

## Important APIs/Data Structures
- `ArenaMap<IDX, V>` stores `Vec<Option<V>>` plus `PhantomData<IDX>`.
- `ArenaMap<Idx<T>, V>` provides constructors, capacity management, `clear`, `shrink_to_fit`, `contains_idx`, `remove`, `insert`, `get`, `get_mut`, value iterators, key/value iterators, and `entry`.
- `Entry`, `VacantEntry`, and `OccupiedEntry` mirror standard map entry APIs with `or_insert`, `or_insert_with`, `or_default`, `and_modify`, insert/get/remove helpers.
- `ArenaMapIter` consumes the map and yields only occupied `(Idx<T>, V)` entries.
- Index and mutable index implementations unwrap occupied entries for direct access.

## Control Flow
Insertion and `entry` convert the typed index to `usize`, resize the vector with `None` up to that slot, and then replace or expose the option. Reads and removals check the vector slot and return `None` when missing. Iterators enumerate all vector slots and filter out empty entries while reconstructing typed indices from positions. `shrink_to_fit` truncates trailing empty slots before shrinking capacity.

## Dependencies
The module depends on `crate::Idx`, standard `Vec<Option<V>>`, `Enumerate`, and `PhantomData`. It intentionally avoids hash maps, trading compact dense-index performance for O(highest index) space use.

## Integration Points
`ArenaMap` is re-exported by `lib.rs` and is designed to accompany `Arena<T>` values when additional per-index metadata is optional or computed separately. The entry API supports accumulation and mutation patterns common in compiler analysis data.

## Risks
- Inserting a very high index allocates a large vector even if few entries are present.
- Direct indexing panics for absent entries.
- The `Index` implementation's generic parameter names are easy to misread, though the key type remains `Idx<V>`.
- Like `Arena`, it has no generation checks; stale or forged indices can address unrelated slots.

## Test/Build Signals
There are no dedicated tests in this listed file, so validation comes from `cargo test -p la-arena`, doctests in `lib.rs`, downstream users, and lint/type checks for the entry and iterator APIs.
