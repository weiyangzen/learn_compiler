# Research: sources/rust/library/portable-simd/crates/core_simd/src/fmt.rs

## Purpose
This file implements `Debug` formatting for `Simd<T, N>` so vectors print like slices or arrays of their lane values.

## Important APIs/Data Structures
The implementation is `impl<T, const N: usize> fmt::Debug for Simd<T, N>` where `T: SimdElement + fmt::Debug`. It delegates formatting to `<[T] as fmt::Debug>::fmt(self.as_array(), f)`.

## Control Flow
Formatting calls `as_array()` to view the lanes as an array reference, then uses the standard slice debug implementation.

## Dependencies
It depends on `core::fmt`, `crate::simd::Simd`, `SimdElement`, and the vector's `as_array` method from the core vector implementation.

## Integration Points
This supports debugging, test assertions, documentation examples, and any downstream code that prints SIMD values.

## Risks
The implementation assumes `as_array` faithfully exposes lane order. Formatting is intentionally not a stable binary representation and should not be used for serialization.

## Test/Build Signals
The embedded doc example compares `format!("{:?}", Simd::<f32, 4>::splat(-1.0))` with array formatting. Documentation tests and any `assert_eq!` failure output exercise this path.
