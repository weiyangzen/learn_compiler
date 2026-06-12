# Research: sources/rust/library/portable-simd/crates/core_simd/src/select.rs

## Purpose
This file defines element-wise selection from two vectors or masks using either a `Mask` or a `u64` bitmask.

## Important APIs/Data Structures
The `Select<T>` trait exposes `select(self, true_values, false_values) -> T`. Implementations cover `Mask<U, N>` selecting `Simd<T, N>`, `u64` selecting `Simd<T, N>`, `Mask<U, N>` selecting `Mask<T, N>`, and `u64` selecting `Mask<T, N>`.

## Control Flow
Mask-based selection casts the mask to the selected vector element's mask representation and calls `simd_select`. Bitmask-based selection chooses an 8/16/32/64 lane backing integer size, fixes endian bit ordering, resizes vectors to the backing width, calls `simd_select_bitmask`, then resizes back to `N`.

## Dependencies
It depends on `FixEndianness`, `Mask`, `MaskElement`, `Simd`, `SimdElement`, and SIMD selection intrinsics.

## Integration Points
Selection is used by comparisons, numeric min/max/clamp/sign methods, mask bitmask conversion, and user-facing branchless lane choice operations.

## Risks
`u64` selection requires `N <= 64`. Endianness corrections must match LLVM's bit ordering. Mask selection relies on casting between mask lane sizes without breaking the all-ones/zero invariant.

## Test/Build Signals
Doc examples cover vector selection, mask selection, and bitmask selection. Additional target-endian and lane-count tests are important for bitmask correctness.
