# Research: sources/rust/library/core/src/slice/sort/unstable/mod.rs

## Purpose
Provides entry points for unstable full and partial slice sorting. The main algorithm is ipnsort, with heapsort for size-optimized or worst-case fallback paths.

## Important APIs/data structures
`sort<T, F>(v, is_less)` sorts the full slice. `partial_sort<T, F, R>(v, range, is_less)` sorts only a requested range while partitioning surrounding elements. Internal `ipnsort` performs run detection and calls unstable quicksort.

## Control flow
`sort` returns for ZSTs and length under 2. Size-optimized/16-bit builds use heapsort. Otherwise length up to 20 uses insertion sort, and larger slices use `ipnsort`. `partial_sort` normalizes the requested range, handles empty or single-element ranges through at most one selection, partitions around the range edges when not too close to slice boundaries, then sorts the reduced middle.

## Dependencies
Uses `SizedTypeProperties`, `RangeBounds`, `slice::range`, selection `partition_at_index`, shared run detection and insertion sort, `cfg_select`, `intrinsics`, `heapsort`, and `quicksort`.

## Integration points
Backs `slice::sort_unstable`, unstable partial sorting APIs, and `select_nth_unstable`-adjacent workflows. It connects shared run detection with quicksort's partitioning and heapsort fallback.

## Risks
`partial_sort` guarantee depends on correct partition-at-index behavior before the final sort. Range normalization can panic through `slice::range` for invalid user ranges. Unstable sorting intentionally does not preserve equal order.

## Test/build signals
No local tests. Important signals include cfg algorithm selection, insertion threshold 20, `PARTITION_THRESHOLD = 8`, and detection/reversal of fully descending existing runs.
