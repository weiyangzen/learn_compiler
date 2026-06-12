# Research: sources/rust/library/coretests/tests/num/dec2flt/float.rs

## Purpose
`float.rs` validates internal float trait constants and integer decomposition used by decimal-to-float conversion.

## Important APIs/Data Structures
- `core::num::imp::Float` and `FloatExt`.
- `core::num::imp::dec2flt::Lemire`.
- `integer_decode()` returns mantissa, exponent, and sign.
- Helper functions `ldexp_f32` and `ldexp_f64` from `crate::num`; `ldexp_f16` is used when available.

## Control Flow
Integer-decode tests cover normal values, negative values, large powers of two, positive and negative zero, infinities, and NaN mantissa/exponent pairs for `f32` and `f64`, with gated `f16` coverage. Constant tests compare internal `Float` associated constants and `Lemire` fast-path bounds to known values for each float type.

## Dependencies
- Depends on private numeric traits and decimal-to-float constants.
- `f16` tests require `target_has_reliable_f16`.
- NaN sign is intentionally ignored because it can differ between runtime operations and LLVM folding.

## Integration Points
- Included by `dec2flt/mod.rs`.
- Supplies sanity coverage for constants consumed by parser fast paths, Lemire conversion, exponent limits, and rounding.

## Risks
- Expected constants are algorithm-critical and exact; changing them may indicate either an intentional algorithm update or a regression.
- NaN payload/sign behavior is target/compiler sensitive, so tests avoid over-constraining it.

## Test/Build Signals
- Passing indicates internal float metadata matches primitive float behavior and conversion algorithm expectations.
- Failures in constants suggest decimal-to-float rounding and saturation paths need review.
