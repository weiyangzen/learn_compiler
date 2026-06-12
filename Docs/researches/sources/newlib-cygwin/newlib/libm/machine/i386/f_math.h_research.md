# Research: sources/newlib-cygwin/newlib/libm/machine/i386/f_math.h

## Purpose

This helper header provides fast finite-number predicates for i386 libm C fast paths.

## Important APIs/Data Structures

- `check_finite(double x)` extracts the high word with `GET_HIGH_WORD`.
- `check_finitef(float x)` extracts the word with `GET_FLOAT_WORD`.
- Both return true when the absolute exponent is below the IEEE infinity exponent.

## Control Flow

The inline helpers mask off the sign bit, subtract the infinity exponent pattern, and use unsigned right shift to produce a branch-friendly finite predicate.

## Dependencies

It depends on `<_ansi.h>` and `fdlibm.h` for integer types and bit-extraction macros.

## Integration Points

`f_exp.c`, `f_expf.c`, `f_pow.c`, and `f_powf.c` include this header before using x87 fast paths that need explicit non-finite handling.

## Risks

The predicates assume IEEE-754 binary32/binary64 layout and fdlibm word macros. Incorrect use on non-IEEE formats would misclassify NaNs and infinities.

## Test/Build Signals

Build signals include clean inclusion from all i386 C fast paths. Tests should confirm finite, infinity, quiet/signaling NaN, signed zero, and subnormal classification.
