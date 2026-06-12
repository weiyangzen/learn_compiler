# Research: sources/rust/library/portable-simd/crates/core_simd/tests/round.rs

## Purpose
Tests SIMD floating rounding operations and unchecked float-to-int conversion against scalar equivalents for `f32` and `f64`.

## Important APIs/Data Structures
Defines `float_rounding_test!` for a float scalar and same-width integer scalar. Generated tests use the `std_float::StdFloat` trait methods `ceil`, `floor`, `round`, `trunc`, `round_ties_even`, and `fract`, plus `core_simd::simd::num::SimdFloat::to_int_unchecked`.

## Control Flow
The macro creates a module per float type. Elementwise tests compare vector rounding functions with scalar methods through `test_helpers`. The `to_int_unchecked` test computes a conservative representable integer range from mantissa digits, generates arrays within that range, converts vector lanes unsafely, and compares with scalar unsafe conversions.

## Dependencies
Depends on `std_float`, `core_simd`, portable SIMD, and `test_helpers` including bit equality and subnormal-flush-aware helpers.

## Integration Points
Covers the temporary `std_float` extension trait and the core SIMD float conversion API. These operations are commonly lowered to target math intrinsics or backend-specific instructions.

## Risks
Floating rounding is sensitive to target behavior, subnormal handling, signed zero, and unsafe conversion preconditions. The computed representable range is intended to avoid undefined behavior in `to_int_unchecked`; incorrect range logic would make the test itself unsound.

## Test/Build Signals
Passing confirms rounding and unchecked int conversion behavior for `Simd<f32, N>` and `Simd<f64, N>` over generated lane counts.
