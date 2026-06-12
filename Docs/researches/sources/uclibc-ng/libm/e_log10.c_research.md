# Research: sources/uclibc-ng/libm/e_log10.c

## Purpose

This file implements double base-10 logarithm through fdlibm argument reduction and conversion from natural-log pieces.

## Important APIs and Data Structures

The API is `double __ieee754_log10(double x)`. Important constants include `two54`, `ivln10`, `log10_2hi`, and `log10_2lo`.

## Control Flow

It classifies invalid, zero, infinite, and NaN inputs; normalizes subnormals; reduces `x` around one; computes `log(x)`-style correction terms; and combines them with split `log10(2)` contributions from the exponent.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

Risks mirror `log` plus conversion-specific rounding. Split high/low constants must be preserved to avoid extra ulp error for powers of ten or powers of two.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
