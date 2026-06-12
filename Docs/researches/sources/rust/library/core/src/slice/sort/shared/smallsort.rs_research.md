# Research: sources/rust/library/core/src/slice/sort/shared/smallsort.rs

## Purpose
Contains small-slice sorting kernels shared by stable and unstable sort implementations. It optimizes base cases for performance while preserving panic safety and using specialization to select safe strategies for `Freeze` and `Copy` types.

## Important APIs/data structures
Traits: `StableSmallSortTypeImpl`, `UnstableSmallSortTypeImpl`, and `UnstableSmallSortFreezeTypeImpl`. Key functions include `insertion_sort_shift_left`, `sort4_stable`, `small_sort_general_with_scratch`, `small_sort_network`, `bidirectional_merge`, `insert_tail`, and `has_efficient_in_place_swap`. Important constants are fallback threshold 16, general/network threshold 32, scratch length 48 for general small sort, and max stack array size 4096 bytes.

## Control flow
Generic non-`Freeze` types fall back to insertion sort. `Freeze` types can use scratch-backed stable small sort: pre-sort 4 or 8 element halves, insertion-extend each half, then bidirectionally merge. `Copy + Freeze` unstable paths may use fixed sorting networks for 9 or 13 element prefixes, finish by insertion sort, and merge halves for longer small slices.

## Dependencies
Uses `MaybeUninit`, `ManuallyDrop`, `ptr`, `slice`, `hint`, `intrinsics`, and `FreezeMarker`.

## Integration points
Stable driftsort/quicksort and unstable ipnsort/quicksort call these as base cases. Stable merge code relies on the same total-order expectations.

## Risks
This is one of the highest-risk files: raw copies, panic guards, specialization, and comparator calls interact. `Freeze` is required where comparisons may inspect copied temporary values. `bidirectional_merge` panics if comparator behavior violates total-order expectations. Scratch size constants and thresholds are coupled to implementation details.

## Test/build signals
No local tests. Build signals include panic-mode cfg attributes, specialization markers, stack size heuristics, and const size checks. Validation should include Miri/panic-safety style tests, duplicate values, non-`Copy` types, large element types, and inconsistent comparators.
