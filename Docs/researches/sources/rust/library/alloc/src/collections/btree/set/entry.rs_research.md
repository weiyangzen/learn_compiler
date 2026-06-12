# Research: sources/rust/library/alloc/src/collections/btree/set/entry.rs

## Purpose
This file implements the unstable `btree_set_entry` API. It adapts `BTreeMap`'s key/value entry machinery to `BTreeSet`, where the key is the stored element and the value is the internal `SetValZST`.

## Important APIs/Data Structures
- `Entry<'a, T, A>` is an enum with `Occupied(OccupiedEntry)` and `Vacant(VacantEntry)`.
- `OccupiedEntry<'a, T, A>` wraps `map::OccupiedEntry<'a, T, SetValZST, A>`.
- `VacantEntry<'a, T, A>` wraps `map::VacantEntry<'a, T, SetValZST, A>`.
- `Entry::insert`, `Entry::or_insert`, and `Entry::get` provide variant-independent access.
- `OccupiedEntry::get` and `remove` expose the stored set element and remove it.
- `VacantEntry::get`, `into_value`, `insert`, and private `insert_entry` expose or insert the pending element.

## Control Flow
`BTreeSet::entry` in `set.rs` obtains a `map::Entry<T, SetValZST, A>` and wraps it in the set-specific enum. For occupied entries, `get` reads the map key and `remove` calls `remove_entry`, returning only the key. For vacant entries, `get` and `into_value` expose the pending key, while insertion writes `SetValZST` as the internal value. `Entry::insert` returns an occupied handle whether the key was already present or had to be inserted; `or_insert` inserts only on vacancy and returns no reference.

## Dependencies
The module depends on `set.rs` for `SetValZST` re-export context, `map` entry types, allocator traits, `Global`, and formatting traits. It is compiled as `mod entry` inside `set.rs` and re-exported under the unstable feature.

## Integration Points
The entry API is used by `BTreeSet::entry`, `get_or_insert`, and examples that manipulate duplicate/singleton tracking without redundant lookups. It sits above all node/search/remove machinery through `BTreeMap` entry internals, so map entry correctness determines structural behavior.

## Risks
The main semantic risk is confusing the pending vacant value with an occupied stored value. `VacantEntry::get` returns the value that would be inserted, not an element in the set. The API is unstable and must track feature-gate and documentation expectations. Removal and insertion must consistently strip or synthesize `SetValZST` so no internal value leaks through public types.

## Test/Build Signals
Signals include unstable-feature tests and doctests for `btree_set_entry`, plus ordinary set insertion/removal behavior. Because this file delegates to map entries, map entry tests are also relevant. Debug formatting should show set values/entries rather than internal zero-sized values.
