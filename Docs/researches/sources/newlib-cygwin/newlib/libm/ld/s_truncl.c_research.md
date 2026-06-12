# Research: sources/newlib-cygwin/newlib/libm/ld/s_truncl.c

## Purpose
Implements `truncl(long double)`, rounding toward zero to an integral long double using bit manipulation rather than arithmetic conversion.

## Important APIs/data structures
The exported API is `truncl`. It uses `union IEEEl2bits` from `fpmath.h` to access exponent, sign, high mantissa, and low mantissa fields. `MANH_SIZE` accounts for implicit versus explicit integer-bit layouts.

## Control flow
The function computes the unbiased exponent `e`. If `|x| < 1`, it raises inexact for nonzero inputs and returns signed zero. If fractional bits are in the high mantissa, it masks both high and low fractional fields. If fractional bits are only in the low mantissa, it masks the low field. Already integral values return unchanged.

## Dependencies
Depends on `float.h`, `math.h`, `stdint.h`, and `fpmath.h`.

## Integration points
This is a standalone public libm routine but depends on the repository's long double layout macros.

## Risks
Bit mask construction is format-sensitive. Incorrect `MANH_SIZE`, implicit integer-bit handling, or mantissa layout assumptions can corrupt NaNs, infinities, or large integers. The `huge + x` pattern intentionally raises inexact.

## Test/build signals
Tests should cover positive/negative fractions, signed zeros, values just below and above powers of two, already-integral values, NaNs, infinities, and both supported long double encodings.
