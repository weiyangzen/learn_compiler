# Research: sources/rust/library/alloctests/tests/sort/known_good_stable_sort.rs

## Purpose
Implements an independent stable merge sort used as a correctness oracle for sort tests. It avoids calling the standard library sort routines that the suite is testing.

## Important APIs/Data Structures
Public `sort<T: Ord>` delegates to private `stable_sort`. Core internals include unsafe `mergesort_main`, recursive `mergesort_core`, `merge`, `unwrap_unchecked`, and allocation guard `BufGuard<T>` using `alloc`/`dealloc`.

## Control Flow
The sorter returns immediately for zero-sized or length < 2 slices. Otherwise it allocates scratch space equal to the slice length, recursively sorts halves, merges into scratch with stable tie behavior, and copies merged data back. `BufGuard` frees scratch memory on drop.

## Dependencies
Imports `alloc::alloc::{Layout, alloc, dealloc}` and `std::ptr`. It relies on unsafe pointer copying and manual allocation contracts.

## Integration Points
Sort tests can compare standard sort output against this known-good stable implementation for clearer failures without circularly using the implementation under test.

## Risks
Unsafe code must maintain allocation size, alignment, non-aliasing, and initialized-value invariants. If the oracle has a bug, it can misdiagnose the standard sort. It panics on scratch allocation failure.

## Test/Build Signals
Downstream tests use this file as a reference. Build with `unsafe_op_in_unsafe_fn` helps ensure unsafe operations are explicit; runtime failures would appear in sort correctness comparisons.
