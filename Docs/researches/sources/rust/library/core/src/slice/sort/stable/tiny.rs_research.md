# Research: sources/rust/library/core/src/slice/sort/stable/tiny.rs

## Purpose
Provides a compact stable mergesort used for binary-size-optimized builds and 16-bit targets. It favors small implementation size over adaptiveness and advanced partitioning.

## Important APIs/data structures
The only exported function is `mergesort<T, F>(v, scratch, is_less)`. It relies on stable `merge::merge` for combining sorted halves.

## Control flow
For length greater than 2, it recursively sorts the left and right halves using unchecked split ranges and then merges at `mid`. For length 2, it swaps the two elements if they are out of order. Length 0 or 1 is already sorted.

## Dependencies
Uses `MaybeUninit`, `ptr`, and `crate::slice::sort::stable::merge`.

## Integration points
Selected by stable `mod.rs` under `feature = "optimize_for_size"` or 16-bit targets. It shares the same scratch buffer allocated by the stable entry point.

## Risks
No run detection means sorted or nearly sorted inputs do not get adaptive benefits. The recursive implementation must receive sufficient scratch for `merge`, and comparator panics rely on merge and simple swap safety.

## Test/build signals
No local tests. Key build signal is cfg selection from the parent module. Tests should cover size-optimized builds, stable equal ordering, odd/even lengths, and the length-2 swap path.
