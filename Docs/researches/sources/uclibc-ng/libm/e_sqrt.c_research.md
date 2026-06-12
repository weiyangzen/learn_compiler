# Research: sources/uclibc-ng/libm/e_sqrt.c

## Purpose

This file implements fdlibm's bit-by-bit IEEE double square root.

## Important APIs and Data Structures

The API is `double __ieee754_sqrt(double x)`. It uses high/low word manipulation, normalization of subnormals, iterative bit construction of the root, and constants `one` and `tiny` to trigger inexact behavior.

## Control Flow

It handles zeros, infinities, NaNs, and negative inputs first. For finite positive values it normalizes the significand and exponent, builds the square root bit by bit using integer arithmetic, performs final rounding based on the active floating environment, and packs the result.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

Risks include rounding-mode sensitivity, subnormal normalization, and bit-pack mistakes. This routine intentionally relies on floating additions near the end to observe rounding/inexact state.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
