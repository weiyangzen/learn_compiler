# Research: sources/rust/library/portable-simd/crates/std_float/tests/float.rs

## Purpose
Property-tests `StdFloat` SIMD math methods for `f32` and `f64` against scalar floating-point methods.

## Important APIs/Data Structures
Defines helper macros `unary_test!`, `unary_approx_test!`, `ternary_test!`, and `impl_tests!`. Generated tests cover `mul_add`, `sqrt`, `sin`, `cos`, `exp`, `exp2`, `ln`, `log`, `log2`, and `log10`, using exact bit equality where appropriate and approximate equality with ULP tolerances for transcendental functions.

## Control Flow
`impl_tests!` creates one module per scalar type. Each generated test uses `test_helpers::test_lanes!` to expand over lane counts and compares vector `StdFloat` methods with scalar functions through elementwise helper routines and precondition filters such as nonnegative input for `sqrt` and positive bases for `log`.

## Dependencies
Depends on `std_float::StdFloat`, `core_simd`, `test_helpers`, proptest, and wasm test support when targeting wasm32.

## Integration Points
Provides the main behavioral test suite for the `std_float` crate and indirectly exercises SIMD intrinsic wrappers used by `round.rs`.

## Risks
Approximate tolerances are chosen per operation and may need adjustment for backend or libm changes. Domain filters must prevent scalar invalid cases from dominating property tests while still preserving meaningful coverage of edge values.

## Test/Build Signals
Passing confirms SIMD math wrappers track scalar float behavior within configured ULP tolerances across generated lanes. Failures typically identify precision, domain, or target-specific math differences.
