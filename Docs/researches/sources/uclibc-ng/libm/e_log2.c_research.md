# Research: sources/uclibc-ng/libm/e_log2.c

## Purpose

This file implements double base-2 logarithm with fdlibm normalization and a polynomial correction in reduced range.

## Important APIs and Data Structures

The API is `double __ieee754_log2(double x)`. Important constants include `ivln2hi`, `ivln2lo`, `Lg1` through `Lg7`, and exponent extraction state.

## Control Flow

It handles zero, negative, infinite, and NaN inputs; normalizes subnormals; extracts the binary exponent; reduces the significand; evaluates the correction polynomial; and combines the result with the integer exponent in base-2 units.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

Risks include exactness around powers of two, subnormal exponent accounting, and maintaining correct invalid/divide-by-zero behavior.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
