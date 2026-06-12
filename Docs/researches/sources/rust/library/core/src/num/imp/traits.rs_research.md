# Research: sources/rust/library/core/src/num/imp/traits.rs

## Purpose

`traits.rs` defines internal numeric traits that let formatting and parsing algorithms share code across primitive integer and floating-point widths. It is unstable and hidden, exposed only for internal implementation and tests.

## Important APIs and Data Structures

- `CastInto<T>` abstracts small lossy casts used by integer trait bounds.
- `Int` describes unsigned integer operations needed by float bit manipulation.
- `Float` defines IEEE-like constants, masks, exponent metadata, special values, classification, and bit access.
- `FloatExt` adds `from_u64_bits` and `integer_decode` for floats whose mantissa fits in `u64`.
- Implementations cover `u16`, `u32`, `u64` for `Int`, and `f32`, `f64`, plus conditional `f16` for `Float`/`FloatExt`.

## Control Flow

`integer_decode` extracts sign, exponent, and mantissa from raw float bits. It identifies subnormal values by zero exponent, shifts their mantissa, restores the hidden bit for normal values, and subtracts exponent bias plus significand bits. `pow2_to_pow10` uses `f64` math in const contexts to derive decimal exponent limits.

## Dependencies

The file depends on `FpCategory`, primitive float constants and methods, `f64::consts::LOG2_10`, formatting/debug traits, and bitwise/shift operator traits.

## Integration Points

`dec2flt`, `flt2dec::decoder`, and `diy_float`-using strategies consume these traits for generic float algorithms. `num/imp/mod.rs` re-exports `Float`, `FloatExt`, and `Int`.

## Risks

Trait constants encode IEEE layout assumptions; any new float type must satisfy them exactly. `integer_decode` conventions are consumed by formatter interval logic, so changes can break decimal formatting. The comment notes `FloatExt` does not apply to future wider types whose mantissa may not fit in `u64`.

## Test and Build Signals

Signals include generic parse/format tests for `f32`, `f64`, and conditional `f16`, bit-level tests for `integer_decode`, special-value classification, subnormal handling, and compile checks for trait visibility under unstable internal features.
