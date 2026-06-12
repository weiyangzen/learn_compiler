# Research: sources/rust/library/portable-simd/crates/core_simd/src/swizzle.rs

## Purpose
This file implements compile-time SIMD lane rearrangement through the `simd_swizzle!` macro, the `Swizzle` trait, and convenience methods for vectors and masks.

## Important APIs/Data Structures
`simd_swizzle!` creates an internal type implementing `Swizzle<N>` with a const `INDEX` array. `Swizzle<const N>` defines `swizzle`, `concat_swizzle`, `swizzle_mask`, and `concat_swizzle_mask`. `Simd<T, N>` gains `reverse`, rotate, shift, `interleave`, `deinterleave`, `resize`, and `extract`. `Mask<T, N>` gains corresponding mask-preserving operations.

## Control Flow
Const evaluation validates indices fit in `u32` and are in range for the input vector or concatenated input pair. Swizzles call `core::intrinsics::simd::simd_shuffle`. Convenience methods build const index arrays and delegate to swizzle or concat-swizzle operations. Mask methods convert to SIMD vectors, perform the lane operation, then reconstruct masks unchecked because source lanes were valid masks.

## Dependencies
It depends on `Simd`, `Mask`, `SimdElement`, `MaskElement`, and `simd_shuffle`.

## Integration Points
Swizzles are re-exported through `simd` and the prelude and are used heavily by examples such as matrix inversion. The `resize` method is also used by selection and float cast workarounds.

## Risks
Index validation happens in const contexts, so diagnostics and compile-time behavior matter. Mask reconstruction relies on swizzles preserving valid mask lane values. Zero-lane vectors are disallowed elsewhere, but methods using `OFFSET % N` assume nonzero `N`.

## Test/Build Signals
Doctests and examples cover swizzle macro use, rotation, shifting, interleave/deinterleave, resize, and extract. Compile-fail or panic tests for out-of-range indices are also valuable.
