# Research: sources/uclibc-ng/libm/e_remainder.c

## Purpose

This file implements IEEE double `remainder`, returning the remainder after rounding the quotient to nearest integer.

## Important APIs and Data Structures

The API is `double __ieee754_remainder(double x, double p)`. It uses `fabs`, `fmod`, bit-word inspection, and a `zero` constant for signed-zero behavior.

## Control Flow

It rejects invalid operands, reduces `x` modulo `2p`, compares against `p/2`, subtracts `p` when needed to implement nearest-even style remainder semantics, and returns a result with the sign of `x` when zero.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

Risks include tie handling at half the divisor, signed-zero preservation, and invalid behavior for zero divisors or infinite dividends.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
