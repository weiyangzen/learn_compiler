# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/float/conv.rs

## Purpose
This module implements soft conversion intrinsics between integers and floating-point types.

## Important APIs/Data Structures
The `int_to_float` submodule contains bit-construction helpers such as `u32_to_f32_bits`, `u64_to_f64_bits`, `u128_to_f128_bits`, `signed`, `m_adj`, and `repr`. Generic helpers `float_to_unsigned_int`, `float_to_signed_int`, and `float_to_int_inner` implement float-to-int conversion. Exported symbols cover `__float*`, `__fix*`, ARM AEABI aliases, UEFI ABI adjustments, and PowerPC f128 aliases.

## Control Flow
Integer-to-float paths compute leading zeros, align the mantissa, classify dropped bits, round to nearest-even, compute biased exponent, and assemble the float representation. Signed conversion uses unsigned absolute value plus a sign bit. Float-to-int paths classify magnitude ranges by exponent bits, reconstruct the integer significand with the implicit bit, shift by exponent, apply sign mapping, saturate out-of-range finite/inf values, and return zero for NaN.

## Dependencies
It depends on `core::ops::Neg` and `crate::support::{CastFrom, CastInto, Float, Int, MinInt}`.

## Integration Points
The conversion symbols are used by compiler lowering for casts. `builtins-test/tests/conv.rs` validates exact conversions against native/apfloat behavior and rounding checks.

## Risks
Rounding-to-even and dropped-bit compression are sensitive to bit width. Out-of-range float-to-int behavior intentionally saturates for these intrinsics but NaN is treated as zero internally while tests skip NaN as undefined. ABI aliases must remain synchronized with platform expectations.

## Test/Build Signals
`conv.rs` tests fuzz integer and float domains, with special cfg exceptions for known platform native conversion bugs.
