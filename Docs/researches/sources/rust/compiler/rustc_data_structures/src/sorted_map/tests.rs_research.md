# Research: sources/rust/compiler/rustc_data_structures/src/sorted_map/tests.rs

## Purpose
This file validates `SortedMap` and `SortedIndexMultiMap` behavior across ordered insertion, lookup, indexing, ranges, removals, and presorted batch insertion.

## Important APIs/Data Structures
Tests exercise `SortedIndexMultiMap::{iter, get_by_key, get_by_key_enumerated, contains_key}`, `SortedMap::{new, insert, get, get_mut, index, range, offset_keys, remove_range, remove, insert_presorted}`, and `IntoIterator`.

## Control Flow
Map tests build simple integer maps and compare collected key/value vectors after each operation. Presorted insertion tests cover non-overlap, equal first/last elements, shuffle fallback, and append-at-end cases.

## Dependencies
The tests import `SortedMap` and `SortedIndexMultiMap` from the parent module.

## Integration Points
They provide executable documentation for the compact ordered-map contract used by compiler data structures that prefer vector layout over tree maps.

## Risks
The tests do not cover invalid presorted inputs, `range_is_empty`, `get_mut_or_insert_default`, `from_presorted_elements`, or stable hashing.

## Test/Build Signals
Expected vectors verify sorted order preservation after each mutating operation and duplicate-key insertion order in the index multi-map.
