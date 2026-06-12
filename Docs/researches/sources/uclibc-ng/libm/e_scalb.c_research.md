# Research: sources/uclibc-ng/libm/e_scalb.c

## Purpose

This file implements legacy double `scalb(x, fn)`, scaling `x` by a floating exponent argument.

## Important APIs and Data Structures

The API is `double __ieee754_scalb(double x, double fn)`. It includes `<errno.h>` and uses `isnan`, `isinf`, `rint`, `scalbn`, and integer limits.

## Control Flow

It returns NaN combinations for NaN inputs, validates that `fn` is an integral finite value when required, maps extreme positive or negative exponents to large bounded `scalbn` calls, and otherwise calls `scalbn(x, (int)fn)`.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

Risks include legacy errno expectations, conversion of large floating exponents to int ranges, and behavior for nonintegral `fn` or infinities.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
