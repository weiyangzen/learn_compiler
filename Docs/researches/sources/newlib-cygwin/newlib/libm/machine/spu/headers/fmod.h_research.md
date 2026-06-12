# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/fmod.h

## Purpose

`fmod.h` implements scalar double `_fmod`, computing the remainder `x - n*y` with quotient rounded toward zero using fixed-point mantissa arithmetic.

## Important APIs/Data Structures

- Public inline: `double _fmod(double x, double y)`.
- Uses double-word shuffles, sign/exponent/mantissa masks, borrow-aware `spu_subx`, and normalization/denormalization paths.
- Uses `errno = EDOM` for zero divisor unless `_IEEE_LIBM` is defined.

## Control Flow

The function promotes inputs, strips signs, extracts exponents and mantissas, returns `x` when `abs(y) > abs(x)`, iteratively subtracts shifted mantissas to compute the fixed-point remainder, normalizes or denormalizes the remaining mantissa, restores the sign of `x`, zeroes flagged zero results, and sets `errno` when `y` is zero in non-IEEE mode.

## Dependencies

It depends on `<spu_intrinsics.h>`, `<errno.h>`, and `headers/vec_literal.h`.

## Integration Points

This is the scalar double modulo helper used by SPU libm. It does not call a division helper, which avoids quotient overflow for large exponent differences.

## Risks

The loop count comes from exponent difference, so performance depends on operand scale. The comment states it returns zero if `y` is denorm or zero. Non-IEEE errno behavior is conditional and must match build configuration.

## Test/Build Signals

Runtime tests should cover `abs(y) > abs(x)`, exact multiples, zero divisor with and without `_IEEE_LIBM`, denorm divisors, sign of result, large exponent gaps, and denormal outputs.
