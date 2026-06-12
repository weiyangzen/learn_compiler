# Research: sources/valgrind/coregrind/m_rangemap.c

## Purpose

`m_rangemap.c` implements a compact map from the entire `UWord` key space to `UWord` values. The map is represented as sorted, non-overlapping, gapless ranges, and updates split/merge ranges while preserving exact coverage.

## Important APIs/data structures

- `Range` stores `key_min`, `key_max`, and `val`.
- `RangeMap` stores allocator/free callbacks, a cost centre, and an `XArray` of `Range` records.
- `VG_(newRangeMap)` creates a map initialized to one range covering `0..~0` with the supplied initial value.
- `VG_(deleteRangeMap)` deletes the range array and the map object.
- `VG_(bindRangeMap)` assigns a value to an inclusive key interval.
- `VG_(lookupRangeMap)` returns the containing interval and value for a key.
- `VG_(sizeRangeMap)` and `VG_(indexRangeMap)` expose the internal range list size and indexed range records.
- Internal helpers `find`, `split_at`, and `preen` provide binary search, boundary creation, and adjacent-same-value coalescing.

## Control flow

Creation installs a single full-address-space range. Binding asserts `key_min <= key_max`, splits at the lower bound, splits just after the upper bound when possible, finds the now-aligned first and last affected ranges, changes their values, and calls `preen` to merge adjacent ranges with equal values. Lookup performs a binary search and returns the exact range currently covering the requested key.

`split_at` finds the range containing the split key. If the key is already the range minimum, no change is needed. Otherwise it inserts a duplicate range after the current one, then rewrites the first range's max and second range's min around the boundary. `preen` scans linearly and removes adjacent same-valued ranges, backing up after each merge to catch cascades.

## Dependencies

The module depends on core basics, assertions, core printing for debug `show`, `XArray` for the mutable range list, and public rangemap declarations. Allocation is provided by caller callbacks.

## Integration points

- Callers can use RangeMap where complete coverage is useful, avoiding failed lookups for unmapped keys.
- `indexRangeMap` provides iteration-style access to the current partition without exposing the `XArray` type.
- The values are plain `UWord`, so users encode pointers, enums, bitsets, or other word-sized payloads externally.

## Risks

- `find` assumes the range list is gapless and sorted; corruption causes panic or wrong mappings.
- `key_max + 1` is avoided at `UWORD_MAX`, but callers must still reason about inclusive upper bounds.
- Binding large fragmented maps can be O(number of affected ranges) after two binary-search splits.
- No validation is done in `indexRangeMap` beyond `XArray` behavior; bad indices are caller errors.
- `preen` only merges equal adjacent values, so semantically equivalent encoded values must be identical words.

## Test/build signals

Tests should cover initial full-range lookup, binding at the bottom and top of `UWord`, middle interval splitting, overlapping rebinding, adjacent equal-value merge behavior, size changes after split/preen, indexed access ordering, and edge cases where `key_max == UWORD_MAX`.
