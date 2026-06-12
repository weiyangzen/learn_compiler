# Research: sources/rust/library/coretests/tests/num/dec2flt/parse.rs

## Purpose
`parse.rs` directly tests internal decimal parser behavior and selected decimal-to-float regression cases.

## Important APIs/Data Structures
- `core::num::imp::dec2flt::{dec2flt, pfe_invalid}`.
- `dec2flt::parse::parse_number`.
- `dec2flt::decimal::Decimal`.
- Helper `new_dec(e, m)` constructs expected positive `Decimal` values.
- `assert_float_result_bits_eq!` compares parsed float bit patterns.

## Control Flow
Initial tests ensure malformed inputs with missing pieces or invalid inserted characters return `pfe_invalid()` for `f32`, `f64`, and gated `f16`. `valid` checks direct `parse_number` results for mantissa/exponent normalization. Regression tests then parse long decimal strings and assert exact `f64` or `f32` bit patterns for historical issues, subnormal boundaries, minimum exponent behavior, maximum finite values, many-digit inputs, and rounding near zero.

## Dependencies
- Depends on private `core::num::imp::dec2flt` parser internals.
- Uses `to_bits()` to compare exact floating-point output.
- `f16` assertions are gated by target support.

## Integration Points
- Included by `dec2flt/mod.rs`.
- Provides the low-level parser and exact-bit regression layer beneath broader literal round-trip tests.
- Exercises decimal parser output and full decimal-to-float conversion.

## Risks
- Long decimal fixtures are hard to audit manually but preserve precise historical boundaries.
- Exact bit assertions are intentionally brittle to rounding changes.
- Error tests assume all listed malformed inputs map to the same invalid parse error.

## Test/Build Signals
- Passing indicates invalid syntax is rejected and critical historical rounding/subnormal regressions remain fixed.
- Failures should be investigated as potential parser validation or exact-rounding regressions.
