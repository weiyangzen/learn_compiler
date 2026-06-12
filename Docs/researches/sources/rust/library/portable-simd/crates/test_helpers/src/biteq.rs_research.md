# Research: sources/rust/library/portable-simd/crates/test_helpers/src/biteq.rs

## Purpose
Provides exact bit-oriented equality for property tests, allowing stable comparison of SIMD results with scalar or alternative expected values.

## Important APIs/Data Structures
Defines trait `BitEq`, implementations for `bool`, integer types, floats (`f16`, `f32`, `f64`), raw pointers, arrays, wrappers `BitEqWrapper` and `BitEqEitherWrapper`, and macro `prop_assert_biteq!` with two- and three-value forms.

## Control Flow
Integer and pointer comparisons use normal equality. Float comparison treats any NaN pair as equal while otherwise comparing raw bit patterns. Array comparison folds lane-wise `biteq`. The three-argument assertion accepts either of two expected values, used for target-specific alternate results.

## Dependencies
Depends on `proptest` assertion macros and the nightly `f16` type via the helper crate.

## Integration Points
Used throughout `test_helpers` elementwise comparison routines and by operation tests that need exact lane results or accepted target-specific flushed results.

## Risks
Treating all NaNs as equal is intentional but hides NaN payload differences. Exact bit equality for non-NaN floats can be too strict unless paired with subnormal flushing or approximate helpers where needed.

## Test/Build Signals
Failures through `prop_assert_biteq!` include debug output with numeric and hex representations, making lane-level mismatches easier to inspect.
