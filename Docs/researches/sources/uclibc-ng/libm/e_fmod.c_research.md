# Research: sources/uclibc-ng/libm/e_fmod.c

## Purpose

This file implements IEEE double floating remainder `fmod`, returning `x - n*y` with the sign of `x` and magnitude less than `|y|`.

## Important APIs and Data Structures

The API is `double __ieee754_fmod(double x, double y)`. It uses high/low word extraction, exponent normalization, sign preservation, and a signed-zero table.

## Control Flow

It rejects invalid cases such as `y == 0`, infinite `x`, or NaN operands; normalizes subnormal operands; repeatedly subtracts aligned significands; normalizes the result; and reapplies the original sign.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

Risks include bit-shift edge cases for subnormals, preserving signed zero, and matching IEEE invalid behavior for zero divisors and infinities.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
