# Research: sources/uclibc-ng/libm/e_pow.c

## Purpose

This file implements double power `x**y`, combining integer-exponent sign logic, logarithmic reduction, and exponential reconstruction.

## Important APIs and Data Structures

The API is `double __ieee754_pow(double x, double y)`. Important data includes many split constants for `log2`, polynomial coefficients `L*` and `P*`, and classification flags for whether `y` is an odd or even integer when `x < 0`.

## Control Flow

It handles all major special cases first, determines sign for negative bases with integer exponents, computes `y*log2(|x|)` with high/low parts, checks overflow/underflow thresholds, approximates the exponential of the fractional part, scales by a power of two, and applies sign.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

This is one of the highest-risk kernels: negative base rules, integer detection for huge `y`, overflow thresholds, and split high/low arithmetic all affect visible C/POSIX behavior.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
