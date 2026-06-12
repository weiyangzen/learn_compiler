# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/fmodf.h

## Purpose

`fmodf.h` implements scalar float `_fmodf`, with a full-range default path and an optional 32-bit integer-range path selected by `FMODF_INTEGER_RANGE`.

## Important APIs/Data Structures

- Public inline: `float _fmodf(float x, float y)`.
- Integer-range path uses `_fabsf`, scalar division, integer truncation, and multiplication.
- Default path uses exponent/mantissa masks, iterative fixed-point subtraction, and conditional `errno = EDOM` for zero divisor.

## Control Flow

In integer-range mode the function computes `abs_y`, divides, truncates the quotient through an `int` cast, and returns the scaled fractional remainder. In full-range mode it promotes inputs, extracts absolute mantissas/exponents, iterates subtract/shift steps by exponent difference, rebuilds a float result with the original sign, returns `x` for smaller dividends, zeroes zero/denorm results, and sets domain errno when appropriate.

## Dependencies

It depends on `<errno.h>`, `<spu_intrinsics.h>`, `headers/vec_literal.h`, and `fabsf.h`.

## Integration Points

This is the scalar float modulo helper for SPU libm and shares scalar absolute-value support with `fabsf.h`.

## Risks

The macro-selected integer path has narrower promised range and can clamp or mis-handle values outside 32-bit integer dynamic range. The default path treats denorms/zero specially and conditionally reports domain errors based on `_IEEE_LIBM`.

## Test/Build Signals

Build tests should cover both macro configurations. Runtime tests should include exact multiples, signs, `abs(y) > abs(x)`, zero divisor errno behavior, denorm/zero operands, and large exponent differences.
