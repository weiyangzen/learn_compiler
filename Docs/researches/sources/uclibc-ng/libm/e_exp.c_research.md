# Research: sources/uclibc-ng/libm/e_exp.c

## Purpose

This file implements the core double exponential function using fdlibm argument reduction and a polynomial approximation to `exp(r)`.

## Important APIs and Data Structures

The API is `double __ieee754_exp(double x)`. Important data includes `ln2HI`, `ln2LO`, `invln2`, polynomial coefficients `P1` through `P5`, and overflow/underflow thresholds.

## Control Flow

It classifies NaN, infinities, and overflow/underflow ranges, reduces `x` to `k*ln2 + r`, approximates the reduced exponential with a rational polynomial, then scales by `2^k` through exponent-word manipulation or `twom1000` for very small results.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

This is a high-risk numerical kernel: threshold constants, split `ln2`, rounding of `k`, and scaling all affect ulp accuracy and exception behavior.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
