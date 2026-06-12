# Research: sources/rust/library/portable-simd/crates/core_simd/tests/swizzle_dyn.rs

## Purpose
Property-tests runtime-indexed dynamic swizzle behavior for `Simd<u8, N>` against a scalar fallback implementation.

## Important APIs/Data Structures
Defines `swizzle_dyn_scalar_ver`, `match_simd_with_fallback`, `test_swizzles_2`, and a local `SwizzleStrategy` trait. It uses `Simd::<u8, N>::swizzle_dyn`, `test_helpers::array::UniformArrayStrategy`, and `prop_assert_biteq!`.

## Control Flow
For each lane count, generated tests produce a value array and index array. The scalar fallback copies `values[idx]` when `idx < N` and leaves zero otherwise. The vector result and scalar result are compared by bit equality.

## Dependencies
Depends on `core_simd`, `test_helpers`, `proptest`, portable SIMD, and `core::{fmt, ops::RangeInclusive}` for the custom strategy.

## Integration Points
Covers dynamic swizzle, which complements compile-time `Swizzle` tests and is useful for algorithms whose lane indices are data-dependent.

## Risks
The custom `u8` strategy emits indices from 0 through 64 so it exercises both in-range and out-of-range behavior, but only for `u8` vectors. Incorrect fallback semantics would skew the oracle for disabled/out-of-range lanes.

## Test/Build Signals
Passing means `swizzle_dyn` agrees with the scalar fallback across generated values, generated indices, and the shared lane matrix.
