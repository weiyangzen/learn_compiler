# Research: sources/rust/src/tools/test-float-parse/src/validate/tests.rs

## Purpose

This unit test module checks the exact-rational parser, float bit decoder, real-value validation, midpoint round-to-even handling, and precomputed float constants used by the validator.

## Important APIs and Data Structures

Important test functions are `test_parse_rational`, `test_decode`, `test_validate`, `test_validate_real`, `test_validate_real_rounding`, and `check_constants`. They use `Rational`, `BigRational`, `FloatRes`, `decode`, `validate`, and `Float::constants`.

## Control Flow

The tests first verify string-to-rational conversion for integers, exponents, decimals, infinities, and NaN. They then validate decoded f32 cases, smoke-test parsing at overflow and underflow extremes, check expected pass/fail real comparisons, and assert midpoint rounding behavior for adjacent f32 values.

## Dependencies

Dependencies are the parent `validate` module, `num::ToPrimitive`, exact rational arithmetic, and f32/f64 constants. The module has access to private validator items through `super::*`.

## Integration Points

It integrates with `cargo test` for `test-float-parse` and provides the strongest fast signal for validator correctness without running huge generators.

## Risks

Risks include hard-coded binary significands and decimal midpoint strings becoming stale if decode normalization changes. The tests focus mainly on f32/f64, so f16 behavior remains mostly covered through integration runs when available.

## Test and Build Signals

Signals are passing unit tests for rational parsing, decode, validation, midpoint rounding, and constants. Failures here should block trusting generator results.
