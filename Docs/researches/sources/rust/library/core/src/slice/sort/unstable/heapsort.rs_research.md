# Research: sources/rust/library/core/src/slice/sort/unstable/heapsort.rs

## Purpose
Implements branch-conscious heapsort as the O(n log n) fallback for unstable quicksort. It also serves as the size-optimized unstable sort implementation.

## Important APIs/data structures
`heapsort<T, F>(v, is_less)` is the crate-visible entry point. `unsafe fn sift_down` restores the max-heap invariant from a given node.

## Control flow
The top-level loop runs backward over `0..len + len / 2`. Indices in the upper half build the heap by sifting internal nodes; indices below `len` swap the current max at index 0 to the end of the shrinking heap and sift down from the root. `sift_down` repeatedly selects the larger child and swaps until the heap invariant holds.

## Dependencies
Uses `cmp`, `intrinsics`, and `ptr` for min, assumptions, and raw non-overlapping swaps.

## Integration points
Called by unstable quicksort when the bad-partition limit reaches zero and by unstable `sort` in size-optimized or 16-bit configurations.

## Risks
`sift_down` is unsafe and depends on callers passing `node <= v.len()`. Comparator inconsistencies can produce unspecified order. Heapsort is unstable, so equal elements may be reordered.

## Test/build signals
No local tests. Signals include `#[inline(never)]` on the fallback entry, `intrinsics::assume`, and size-optimized selection from `unstable::mod`. Tests should include fallback-forced quicksort, empty/singleton slices, and large duplicate sets.
