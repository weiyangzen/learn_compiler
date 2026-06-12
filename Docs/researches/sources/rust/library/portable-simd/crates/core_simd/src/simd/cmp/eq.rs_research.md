# Research: sources/rust/library/portable-simd/crates/core_simd/src/simd/cmp/eq.rs

## Purpose
This file defines lane-wise equality and inequality comparison traits for SIMD vectors, masks, and pointer vectors.

## Important APIs/Data Structures
`SimdPartialEq` exposes associated type `Mask` plus `simd_eq` and `simd_ne`. Implementations cover numeric `Simd<T, N>`, `Mask<T, N>` for mask integer types, `Simd<*const T, N>`, and `Simd<*mut T, N>`.

## Control Flow
Numeric and mask implementations call `simd_eq` or `simd_ne` intrinsics and wrap the result in `Mask::from_simd_unchecked`. Pointer implementations compare pointer addresses through `addr()` from pointer traits.

## Dependencies
It depends on `Mask`, `Simd`, `SimdElement`, pointer traits `SimdConstPtr` and `SimdMutPtr`, and SIMD comparison intrinsics.

## Integration Points
Equality masks feed selection, ordering, numeric classification, division guards, and user code. Pointer equality integrates with the strict-provenance-aware pointer API by comparing address vectors.

## Risks
Unchecked mask construction assumes comparison intrinsics always return valid all-ones/zero mask lanes. Pointer comparisons compare addresses and do not preserve or inspect provenance semantics.

## Test/Build Signals
Tests should cover numeric equality, mask equality, pointer equality/inequality, and NaN behavior for floating comparisons.
