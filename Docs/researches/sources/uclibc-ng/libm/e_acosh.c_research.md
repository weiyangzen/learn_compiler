# Research: sources/uclibc-ng/libm/e_acosh.c

## Purpose

This file implements double inverse hyperbolic cosine `__ieee754_acosh` with separate formulas for large, moderate, near-one, and invalid inputs.

## Important APIs and Data Structures

The internal API is `double __ieee754_acosh(double x)`. Important constants include `one`, `ln2`, and split thresholds based on the high word of `x`.

## Control Flow

It returns NaN for `x < 1`, exact zero for `x == 1`, `log(2x)` for very large finite `x`, `log(2x - 1/(x + sqrt(x*x-1)))` for `x > 2`, and `log1p(t + sqrt(2t + t*t))` for `x` near one.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

The near-one path depends on `log1p` to avoid cancellation. Domain classification must distinguish `x == 1`, `x < 1`, large finite values, and infinities exactly.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
