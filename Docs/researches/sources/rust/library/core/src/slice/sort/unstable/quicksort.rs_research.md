# Research: sources/rust/library/core/src/slice/sort/unstable/quicksort.rs

## Purpose
Implements unstable quicksort for ipnsort, including multiple partition kernels selected by type size and size-optimization cfg. It targets fast average behavior with heapsort as a worst-case fallback.

## Important APIs/data structures
`quicksort<T, F>(v, ancestor_pivot, limit, is_less)` is the non-size-optimized sorter. `partition<T, F>(v, pivot, is_less) -> usize` is also reused by selection. Partition kernels are `partition_lomuto_branchless_cyclic`, `partition_lomuto_branchless_simple`, and `partition_hoare_branchy_cyclic`. Gap protection uses `GapGuard`, `GapGuardRaw`, and `PartitionState`.

## Control flow
Quicksort small-sorts under the specialized threshold, falls back to heapsort after too many imbalanced partitions, selects a pivot, handles duplicate-heavy ancestor pivots with an equality partition, partitions, recursively sorts the left side, and loops on the right side. `partition` swaps the pivot to the front, delegates to a selected partition kernel over the remaining slice, then swaps the pivot into its final position.

## Dependencies
Uses `ManuallyDrop`, optional `mem`, shared `choose_pivot`, `UnstableSmallSortTypeImpl`, unstable `heapsort`, `cfg_select`, `intrinsics`, and `ptr`.

## Integration points
Called by `unstable::ipnsort` and `select::partition_at_index`. The public partition behavior is central to select and partial-sort correctness.

## Risks
Partitioning is panic-safety and aliasing sensitive. Gap guards must restore temporarily duplicated values if comparisons panic. The branchless cyclic path has Stacked Borrows-specific raw guard handling. Large types use Hoare-style branchy partition to reduce moves; changing thresholds can affect code size and performance.

## Test/build signals
No local tests. Signals include `feature = "optimize_for_size"`, `MAX_BRANCHLESS_PARTITION_SIZE = 96`, manual unroll length, bad-partition limit, and heapsort fallback. Tests should cover comparator panics, interior mutability, duplicate-heavy input, and partition return bounds.
