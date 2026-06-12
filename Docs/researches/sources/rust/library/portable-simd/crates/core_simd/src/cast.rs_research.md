# Research: sources/rust/library/portable-simd/crates/core_simd/src/cast.rs

## Purpose
This file defines the sealed `SimdCast` marker trait used to constrain element types that can participate in SIMD element-wise casts.

## Important APIs/Data Structures
`SimdCast` extends a private unsafe `sealed::Sealed` trait and `SimdElement`. Implementations are provided for primitive signed integers, unsigned integers, `usize`/`isize`, and floating types `f16`, `f32`, and `f64`.

## Control Flow
There is no runtime control flow. The file provides compile-time trait implementations that authorize calls to casting intrinsics used by vector numeric APIs.

## Dependencies
It depends on `crate::simd::SimdElement` and primitive numeric types. The safety comments state that primitive number types are valid for `simd_cast` or `simd_as`.

## Integration Points
`SimdCast` appears in `SimdFloat::cast`, `SimdFloat::to_int_unchecked`, `SimdInt::cast`, `SimdUint::cast`, and mask casting/select support. It forms a shared bound for public conversion APIs.

## Risks
Adding an unsupported type would make unsafe intrinsic calls invalid. Removing a primitive implementation would break public cast APIs for that type.

## Test/Build Signals
Generic cast tests and code using `Simd::cast` across numeric types validate this trait. Clippy and docs also ensure trait bounds remain visible and coherent.
