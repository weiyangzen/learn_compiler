# Research: sources/rust/compiler/rustc_data_structures/src/sorted_map.rs

## Purpose
`SortedMap` is a compact vector-backed ordered map optimized for small maps and cheap ordered iteration/range access, trading off O(n) insertion/removal.

## Important APIs/Data Structures
`SortedMap<K, V>` stores `Vec<(K, V)>` sorted by key. APIs include `new`, `from_presorted_elements`, `insert`, `remove`, `get`, `get_mut`, `get_mut_or_insert_default`, `iter`, `keys`, `values`, `range`, `range_is_empty`, `remove_range`, `offset_keys`, and `insert_presorted`. It re-exports `SortedIndexMultiMap`.

## Control Flow
Lookups use binary search. Insert overwrites existing keys or inserts at the returned position. Range methods compute slice indices from bounds. `insert_presorted` fast-paths when an incoming sorted run can be spliced as a contiguous block.

## Dependencies
The module uses standard ordering/range traits, `TrustedLen`, rustc encoding/decoding derives, and stable hashing traits.

## Integration Points
Stable hashing is available when keys have stable ordering and values are stable hashable. Consumers can use slice ranges for efficient batch operations.

## Risks
`from_presorted_elements` and `insert_presorted` rely on caller-supplied sorted/no-duplicate preconditions, checked only by debug assertions in one constructor. `offset_keys` must not change key ordering.

## Test/Build Signals
`tests.rs` covers insertion ordering, get/index, ranges, key offsets, range removal, removal, and several `insert_presorted` cases.
