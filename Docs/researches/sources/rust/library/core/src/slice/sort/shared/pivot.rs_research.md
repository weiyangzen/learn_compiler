# Research: sources/rust/library/core/src/slice/sort/shared/pivot.rs

## Purpose
Selects high-quality pivot indices for quicksort and introselect. The algorithm samples positions adaptively, approximating a median of about `sqrt(n)` elements while keeping recursion logarithmic in sample regions.

## Important APIs/data structures
`choose_pivot<T, F>(v, is_less) -> usize` is the exported helper. Internal helpers are `median3_rec` and `median3`. `PSEUDO_MEDIAN_REC_THRESHOLD` controls when recursive pseudomedian sampling starts.

## Control flow
`choose_pivot` aborts for slices shorter than 8, then divides the slice into eighth-based regions near the beginning, middle, and end. For smaller inputs it computes a median of three directly. For larger inputs it recursively computes medians within each sampled region and then returns the median of those three candidate pointers.

## Dependencies
Uses `crate::{hint, intrinsics}`. Unsafe pointer arithmetic avoids slice construction overhead in recursive sampling, and `hint::assert_unchecked` communicates the final in-bounds result.

## Integration points
Used by stable quicksort, unstable quicksort, and non-size-optimized selection. Its comparator calls participate directly in sort ordering and duplicate handling downstream.

## Risks
The function assumes `len >= 8`; violating that aborts. Pointer offsets are valid only because sampled regions are derived from the original slice and `len / 8`. Comparator side effects can influence pivot choice, so callers must still maintain panic and mutation safety.

## Test/build signals
No local tests. Relevant build signal is the recursive threshold and unsafe assertions. Changes should be checked against sorting/select tests for already sorted, random, low-cardinality, and adversarial inputs.
