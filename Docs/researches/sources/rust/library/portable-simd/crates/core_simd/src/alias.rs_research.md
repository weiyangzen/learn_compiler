# Research: sources/rust/library/portable-simd/crates/core_simd/src/alias.rs

## Purpose
This file defines public type aliases for common SIMD vector and mask shapes, such as `i32x4`, `f64x8`, and `mask32x16`.

## Important APIs/Data Structures
The `alias!` macro maps primitive element types and lane counts to `pub type` aliases of `Simd<T, N>`. The `mask_alias!` macro maps signed mask element types and lane counts to `Mask<T, N>`. Helper macros `number!` and `plural!` generate readable documentation text.

## Control Flow
The macros expand at compile time into a large set of public aliases for integer, pointer-sized integer, and floating vector element types, plus mask aliases grouped by element width.

## Dependencies
The aliases depend on `$crate::simd::Simd` and `$crate::simd::Mask`, which are exported by the module wiring in `mod.rs`.

## Integration Points
These aliases are re-exported through `simd` and through `simd::prelude`, making them the ergonomic entry point for users and examples.

## Risks
Alias coverage must remain consistent with supported `SimdElement` and `MaskElement` types. Mask layout is documented as unspecified, so external code must not rely on the alias being equivalent to an array.

## Test/Build Signals
Build and documentation generation validate that aliases resolve and docs compile. Examples and tests that use aliases such as `f32x4`, `f64x2`, and `mask32x4` provide additional coverage.
