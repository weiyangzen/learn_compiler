# Research: sources/rust/library/portable-simd/crates/std_float/src/lib.rs

## Purpose
Defines the `StdFloat` trait, a temporary SIMD floating-point extension API for operations that may require OS/libm support and therefore belong in a std-adjacent crate rather than core SIMD.

## Important APIs/Data Structures
The sealed `StdFloat` trait provides default methods `mul_add`, `sqrt`, `sin`, `cos`, `exp`, `exp2`, `ln`, `log`, `log2`, `log10`, `ceil`, `floor`, `round`, `trunc`, and `round_ties_even` using `core::intrinsics::simd`, plus required `fract`. Implementations are provided for `Simd<f16, N>`, `Simd<f32, N>`, and `Simd<f64, N>`, with `fract` defined as `self - self.trunc()`.

## Control Flow
Most trait methods are thin inline wrappers around SIMD intrinsics and return a new vector. `log` computes `ln(self) / ln(base)`. The crate conditionally imports `core::simd` in std context or `core_simd::simd` under the `as_crate` feature, and seals implementations to the supported float SIMD types.

## Dependencies
Depends on nightly `portable_simd`, `core_intrinsics`, and `f16` when built as a crate; on `core::intrinsics::simd`; and on either `core::simd::Simd` or `core_simd::simd::Simd` depending on feature mode.

## Integration Points
Used by portable-simd tests for math and rounding behavior, and it models float methods expected to live outside pure `core` support because of possible runtime math library requirements.

## Risks
Intrinsic semantics and platform math behavior can differ for NaNs, signed zero, subnormals, precision, and unavailable hardware operations. The trait is sealed and temporary by design, so stabilization or API migration can require coordinated updates to tests and downstream crates.

## Test/Build Signals
`std_float/tests/float.rs` and `core_simd/tests/round.rs` validate these methods against scalar float behavior with exact or approximate comparisons. Build failures often indicate feature-gate or import-mode drift.
