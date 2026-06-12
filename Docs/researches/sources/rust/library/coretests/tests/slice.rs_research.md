# Research: sources/rust/library/coretests/tests/slice.rs

## Purpose
This file is a comprehensive test suite for slice APIs, including searching, sorting helpers, iterator families, chunk/window iterators, indexing, rotation, selection, memchr fallbacks, alignment, deduplication, copying, splitting, raw construction, flattening, disjoint mutable access, and shifting.

## Important APIs/Data Structures
It imports `Cell`, `Ordering`, `MaybeUninit`, `NonZero`, `Range`, `RangeInclusive`, and `core::slice`. Major APIs include `position`, `rposition`, `binary_search`, `binary_search_by`, `partition_point`, `advance_by`, `advance_back_by`, `nth`, `nth_back`, `chunks*`, `rchunks*`, `windows`, `array_windows`, `iter`, `iter_mut`, `SliceIndex` methods, `find`/`rfind`, folds, `rotate_left`, `rotate_right`, `select_nth_unstable`, `align_to`, `partition_dedup*`, `copy_within`, `is_sorted*`, `swap`, `split_first_chunk_mut`, `split_last_chunk_mut`, `split_once`, `rsplit_once`, `split_off*`, pointer-range constructors, `as_flattened`, `get_disjoint_mut`, `from_raw_parts`, `shift_left`, and `shift_right`.

## Control Flow
The file is organized as many small independent tests. Iterator and chunk tests assert counts, nth behavior, reverse traversal, exact remainders, zipping, aliasing safety, and ZST handling. The `slice_index` module uses macros to test all indexing methods and generated panic cases. Later sections test rotations by brute force, unstable selection panic boundaries, memchr forward/reverse fallback behavior, alignment splitting, dedup partitions, copy-within panics, destructor execution, split-off state mutation, raw pointer range reconstruction, flatten overflow panics, disjoint mutable borrowing success/failure, const raw-parts creation, and left/right shift helpers.

## Dependencies
It depends on `core::slice`, allocation for `Vec`, panics with exact messages, Miri cfg exclusions for very large or slow checks, and internal `core::slice::memchr` fallback functions.

## Integration Points
Slice APIs are foundational for arrays, vectors, strings, iterators, sorting/searching, and unsafe memory views. This file also interacts with range/indexing semantics from `core::ops` and pointer construction from `core::ptr`.

## Risks
High-risk areas include aliasing in mutable chunk iterators, ZST and `usize::MAX` edge cases, overflow in binary search and flattening, exact panic diagnostics, unsafe unchecked indexing, alignment splitting correctness, and ensuring `get_disjoint_mut` rejects overlapping or out-of-bounds ranges.

## Test/Build Signals
Passing tests show slice APIs maintain expected iterator contracts, panic messages, unsafe helper behavior, const support, overflow protection, destructor behavior, and mutable aliasing guarantees across normal, empty, ZST, and large-boundary cases.
