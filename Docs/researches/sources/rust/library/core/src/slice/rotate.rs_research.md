# Research: sources/rust/library/core/src/slice/rotate.rs

## Purpose
Implements the raw slice rotation primitive used by higher-level slice APIs. `ptr_rotate` rotates the contiguous range `[mid - left, mid + right)` so the right run moves before the left run, while preserving all elements and supporting `const unsafe fn` use.

## Important APIs/data structures
The public-in-module entry point is `pub(super) const unsafe fn ptr_rotate<T>(left, mid, right)`. Internals are `ptr_rotate_memmove`, `ptr_rotate_gcd`, `ptr_rotate_swap`, and `const_min`. `BufType = [usize; 32]` defines the fixed stack buffer used by the memmove path. `MaybeUninit<(BufType, [T; 0])>` gives stack storage aligned for `T`.

## Control flow
`ptr_rotate` returns immediately for zero-sized types and no-op rotations. It chooses:
- `ptr_rotate_memmove` when the smaller side fits in the stack buffer.
- `ptr_rotate_gcd` for small total rotations or large `T`, moving elements along modulo cycles with one temporary.
- `ptr_rotate_swap` otherwise, repeatedly swapping adjacent chunks and shrinking the remaining rotation.

## Dependencies
Uses `crate::mem::{MaybeUninit, SizedTypeProperties}` for ZST detection and scratch storage, and `crate::ptr` for raw copies, replacements, and non-overlapping swaps.

## Integration points
This file is a low-level helper for slice rotation operations. Callers must supply a valid readable and writable range around `mid`; the function itself only enforces trivial no-op cases.

## Risks
The whole module is pointer-arithmetic heavy. Soundness depends on `left`, `mid`, and `right` describing one allocation and valid initialized elements. The GCD algorithm has subtle cycle and overflow invariants; the memmove path relies on scratch capacity checks matching `T` size.

## Test/build signals
There are no local tests in this file. Build signals are `const unsafe fn` restrictions, `feature = "optimize_for_size"` branches, ZST handling via `T::IS_ZST`, and extensive inline SAFETY comments that should be preserved when changing algorithms.
