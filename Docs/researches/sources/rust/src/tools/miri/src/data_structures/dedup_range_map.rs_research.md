# Research: sources/rust/src/tools/miri/src/data_structures/dedup_range_map.rs

## Purpose
This file implements a compact range map for allocation-sized integer indices. Instead of storing one value per byte, it stores contiguous ranges with shared data and splits or merges ranges as callers mutate subranges.

## Important APIs and Data Structures
- `Elem<T>` stores a non-empty `Range<u64>` and associated data.
- `DedupRangeMap<T>` stores sorted, contiguous elements in a `Vec`.
- `new` initializes a map covering `0..size` with one value.
- `size` returns the current covered size.
- `iter` reads all elements overlapping a requested range without splitting edge elements.
- `iter_mut` splits boundaries to provide mutable elements constrained to the requested range and opportunistically merges adjacent equal blocks.
- `iter_all`, `iter_mut_all`, and `merge_adjacent_thorough` expose whole-map traversal and cleanup.

## Control Flow
Lookups use binary search in `find_offset` to locate the element containing an offset. Mutable iteration first splits the starting element if the requested offset lands in the middle, then scans to the end while attempting bounded duplicate coalescing, splits the ending element if needed, and returns a mutable slice over exactly the affected elements. Empty ranges return empty iterators and avoid splitting. Thorough merging rebuilds the vector while combining adjacent elements with equal data.

## Dependencies
The map depends only on `std::ops`, `rustc_abi::Size`, and generic trait bounds on `T` for clone, equality, or copy in tests. It is a reusable local data structure for Miri allocation metadata that needs byte-range state.

## Integration Points
Callers can use `DedupRangeMap` for per-byte or per-range metadata such as initialization, provenance, or tracking state where equal adjacent ranges should remain compact. Iteration APIs expose ranges but explicitly warn that callers must not rely on the exact internal split layout.

## Risks
`find_offset` unwraps binary-search success, so callers must not query out-of-bounds non-empty ranges. Mutable iteration has several index adjustments after splits and merges, so invariant regressions can produce wrong mutation ranges. Read-only `iter` does not split boundary elements and warns against mutation through interior mutability. Exact range coalescing is observable via iteration but not stable API behavior.

## Test and Build Signals
The file contains unit tests for insertion by mutation, gaps, zero-length mutation, out-of-range panics, and empty maps. Additional signals should cover larger maps, repeated merge patterns, and callers that depend on whole-map size invariants.
