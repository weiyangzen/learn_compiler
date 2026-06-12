# Research: sources/rust/compiler/rustc_data_structures/src/sorted_map/index_map.rs

## Purpose
`SortedIndexMultiMap` combines insertion-order storage with sorted-key lookup and typed indices. It is a multi-map, allowing duplicate keys while yielding duplicates in insertion order.

## Important APIs/Data Structures
The type stores `items: IndexVec<I, (K, V)>` in insertion order and `idx_sorted_by_item_key: Vec<I>` sorted by key. APIs include `new`, `len`, `is_empty`, insertion-order iterators, indexed `get`, `get_by_key`, `get_by_key_enumerated`, `contains_key`, `FromIterator`, and indexing by typed index.

## Control Flow
Construction collects items into an `IndexVec`, creates all indices, and stable-sorts indices by each item's key. Lookup uses `partition_point` to find the lower bound in the sorted index vector, then `map_while` yields matching entries.

## Dependencies
The module uses `rustc_index::{Idx, IndexVec}`, `Hash`, and the `StableHash` derive. The sorted index field is ignored for stable hashing because it is derived from observable items.

## Integration Points
This supports compiler tables that need stable index identities and ordered key queries without rearranging the underlying item order.

## Risks
The structure is not optimized for in-place mutation; the documentation warns that single insertions are O(n), and this implementation only supports bulk construction through `FromIterator`.

## Test/Build Signals
The sorted map tests validate duplicate-key lookup, insertion-order iteration, indexing, and key containment.
