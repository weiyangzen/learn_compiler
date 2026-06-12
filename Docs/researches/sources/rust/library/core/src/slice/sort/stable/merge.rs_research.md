# Research: sources/rust/library/core/src/slice/sort/stable/merge.rs

## Purpose
Merges two adjacent sorted runs in a mutable slice while preserving stability. It copies the shorter run into scratch and merges into the original slice with panic-safe gap tracking.

## Important APIs/data structures
`merge<T, F>(v, scratch, mid, is_less)` is the exported function. `MergeState<T>` tracks the remaining scratch range and destination gap. Its methods `merge_up` and `merge_down` merge forward or backward depending on which side was copied.

## Control flow
If the split is invalid or scratch is too small for the shorter run, the function returns. Otherwise it copies the shorter side to scratch. If the left run is shorter it merges forward against the right run; if the right run is shorter it merges backward against the left run. Dropping `MergeState` copies any remaining scratch elements into the outstanding gap.

## Dependencies
Uses `MaybeUninit`, `cmp`, and `ptr`. It relies on raw pointer copying and `MaybeUninit::cast_init`-style access to scratch.

## Integration points
Used by stable driftsort and the tiny stable mergesort. Small-sort code has a separate bidirectional merge optimized for fixed small inputs, but shares the same ordering assumptions.

## Risks
Safety depends on scratch capacity matching the shorter run and the two input runs already being sorted. Panic safety is centralized in `MergeState::drop`; any change to merge pointer advancement must preserve the invariant that `start..end` can be copied to `dst`.

## Test/build signals
No local tests. Build validation should include panic-in-comparator tests, stable equal-element ordering, left-shorter and right-shorter cases, empty/invalid `mid` no-op behavior, and insufficient scratch no-op behavior.
