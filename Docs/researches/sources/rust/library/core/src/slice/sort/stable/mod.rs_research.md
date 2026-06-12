# Research: sources/rust/library/core/src/slice/sort/stable/mod.rs

## Purpose
Provides the stable slice sort entry point and allocates scratch storage for either driftsort or binary-size-optimized mergesort. It also defines the buffer abstraction used from `core` without direct allocation.

## Important APIs/data structures
`sort<T, F, BufT: BufGuard<T>>(v, is_less)` is the public implementation entry. `BufGuard<T>` abstracts heap-backed uninitialized storage. `AlignedStorage<T, N>` provides stack scratch aligned for `T`.

## Control flow
The entry point returns for ZSTs and length under 2. On `optimize_for_size` or 16-bit targets it allocates `len / 2` scratch and calls `tiny::mergesort`. Otherwise length up to 20 uses insertion sort, and larger inputs call `driftsort_main`. `driftsort_main` computes scratch capacity, prefers a 4 KiB stack buffer, falls back to `BufT`, decides eager mode for small-ish inputs, and calls `drift::sort`.

## Dependencies
Uses `SizedTypeProperties`, `MaybeUninit`, `cfg_select`, `intrinsics`, `cmp`, shared small-sort helpers, and stable submodules `merge`, `drift`, `quicksort`, or `tiny` depending on cfg.

## Integration points
This is the bridge from slice stable sorting APIs to concrete algorithms. Allocation is supplied by an outer crate implementing `BufGuard`, allowing sort logic to live in `core`.

## Risks
Scratch allocation formulas are tied to driftsort's unsorted run size and small-sort scratch requirements. `AlignedStorage::as_uninit_slice_mut` divides by `size_of::<T>()`, but ZSTs have already returned. Cfg differences must keep both size-optimized and normal builds correct.

## Test/build signals
No local tests. Build signals include target pointer width, `feature = "optimize_for_size"`, stack-vs-heap scratch paths, and length threshold 20. Tests should exercise ZST, tiny, small, large, stable duplicates, and allocation boundary behavior.
