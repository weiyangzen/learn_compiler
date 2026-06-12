# Research: sources/rust/library/portable-simd/crates/test_helpers/src/approxeq.rs

## Purpose
Provides approximate equality assertions for property tests, especially floating-point SIMD tests that tolerate bounded ULP differences.

## Important APIs/Data Structures
Defines trait `ApproxEq`, implementations for booleans, integer types, floats (`f32`, `f64` via `float_cmp::ApproxEq`), arrays, `ApproxEqWrapper`, and macro `prop_assert_approxeq!`.

## Control Flow
Tests wrap actual values in `ApproxEqWrapper` with an allowed ULP count and compare them to expected values through `PartialEq`. Array comparison applies approximate equality lane-by-lane and debug formatting prints wrapped elements.

## Dependencies
Depends on `float-cmp` for float ULP comparison and `proptest` for assertion macros.

## Integration Points
Used by `std_float` tests and helper routines such as `test_unary_elementwise_approx` and `test_binary_elementwise_approx`.

## Risks
Approximate comparison can hide small backend differences by design; tolerances must remain operation-specific and justified. `f16` is not implemented here, so half precision tests rely on bit equality or other helpers.

## Test/Build Signals
Failures through `prop_assert_approxeq!` indicate values exceeded the configured ULP tolerance and include custom debug formatting for diagnosis.
