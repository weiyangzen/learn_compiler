# Research: sources/rust/library/core/src/slice/sort/stable/quicksort.rs

## Purpose
Implements stable quicksort and stable partitioning for driftsort. It handles random and low-cardinality inputs efficiently while preserving relative order within partitions.

## Important APIs/data structures
`quicksort<T, F>(v, scratch, limit, left_ancestor_pivot, is_less)` is the entry point. `stable_partition` copies values into scratch left-to-right for less-than elements and right-to-left for the rest. `PartitionState<T>` tracks scan, scratch base, reverse scratch pointer, and left count. `IsFreeze` plus `has_direct_interior_mutability` determines whether temporary pivot copies can be used.

## Control flow
The quicksort loop small-sorts below the specialized threshold. If the bad-partition limit reaches zero it falls back to eager driftsort. It chooses a pivot, optionally compares against an ancestor pivot for duplicate handling, stable-partitions, partitions equal values when needed, recurses on the right side, and iterates on the left side.

## Dependencies
Uses `MaybeUninit`, `ptr`, `intrinsics`, shared `choose_pivot`, `StableSmallSortTypeImpl`, and `FreezeMarker`.

## Integration points
Called by driftsort to sort unsorted logical runs and by driftsort's fallback path. Its scratch requirement is coordinated with `stable::mod` allocation.

## Risks
The stable partition copies every element to scratch and back; scratch length must be at least `v.len()`. Interior mutability is a soundness concern, so non-`Freeze` types cannot rely on a copied ancestor pivot. Panic or invalid comparator behavior leaves state sound but unspecified.

## Test/build signals
No local tests. Important signals include bad-partition limit, small-sort threshold, duplicate/equal partition path, `Freeze` specialization, and fallback to driftsort. Miri-style checks around interior mutability would be especially valuable.
