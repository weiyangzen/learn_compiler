# Research: sources/uclibc-ng/libm/e_lgamma_r.c

## Purpose

This file implements reentrant log-gamma `lgamma_r`, helper `sin_pi`, and `tgamma` using fdlibm coefficient sets over multiple argument intervals.

## Important APIs and Data Structures

Important APIs are `double __ieee754_lgamma_r(double x, int *signgamp)`, `double sin_pi(double x)`, and `double __ieee754_tgamma(double x)`. Data includes coefficient arrays for intervals near 1, 2, and larger arguments, plus `signgamp` for the gamma sign.

## Control Flow

The function classifies special values and negative integers, uses reflection through `sin_pi` for negative nonintegers, selects rational approximations around key intervals, and uses Stirling-style expansion for large values. `tgamma` exponentiates `lgamma_r` and applies the sign.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

Risks include reflection formula poles, sign reporting through `signgamp`, overflow when `tgamma` exponentiates, and interval-boundary accuracy around 1 and 2.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
