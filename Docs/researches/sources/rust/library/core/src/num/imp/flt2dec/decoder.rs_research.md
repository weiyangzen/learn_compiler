# Research: sources/rust/library/core/src/num/imp/flt2dec/decoder.rs

## Purpose

`decoder.rs` decomposes primitive floats into unsigned finite values and rounding intervals for decimal formatting. It converts `f32`, `f64`, and conditionally `f16` into categories that formatting algorithms can consume uniformly.

## Important APIs and Data Structures

- `Decoded { mant, minus, plus, exp, inclusive }` describes a finite value and its rounding interval.
- `FullDecoded` distinguishes `Nan`, `Infinite`, `Zero`, and `Finite(Decoded)`.
- `DecodableFloat` extends `FloatExt + Copy` with `min_pos_norm_value`.
- `decode<T: DecodableFloat>(v) -> (bool, FullDecoded)` returns sign and decoded class.

## Control Flow

`decode` calls `integer_decode`, checks the IEEE category, and builds interval bounds. Subnormals use symmetric one-unit ranges. Normal values use doubled mantissas; the minimum positive normal gets an asymmetric lower interval because its lower neighbor is subnormal. `inclusive` is set when the original mantissa is even.

## Dependencies

The file depends on `crate::num::FpCategory` and `FloatExt::integer_decode` from `traits.rs`. It is re-exported by `flt2dec/mod.rs`.

## Integration Points

All high-level flt2dec formatting helpers decode the input before choosing special-value formatting or passing `Decoded` into Grisu/Dragon digit-generation functions. The sign output is also used by `determine_sign`.

## Risks

Formatting correctness depends on exact rounding interval construction, especially around zero, subnormals, and the minimum normal. Misclassifying `inclusive` would change tie handling in Dragon and Grisu.

## Test and Build Signals

Signals include formatting tests for NaN, infinities, signed zero, subnormals, minimum normal values, powers of two, and even/odd mantissa tie cases. Conditional `f16` builds should validate the same decoding behavior when enabled.
