# Research: sources/uclibc-ng/libm/e_atanh.c

## Purpose

This file implements double inverse hyperbolic tangent `__ieee754_atanh` with domain handling around `|x| = 1`.

## Important APIs and Data Structures

The API is `double __ieee754_atanh(double x)`. Important constants are `one`, `huge`, `zero`, and bit masks for `|x|`.

## Control Flow

It rejects `|x| > 1` with NaN, returns infinities for `|x| == 1`, returns `x` for tiny inputs while forcing inexact when needed, and otherwise computes either `0.5*log1p(2x + 2x*x/(1-x))` or `0.5*log1p(2x/(1-x))`, restoring the input sign.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

The function is sensitive near `|x| = 1` and near zero. Using ordinary `log` instead of `log1p` or mishandling sign restoration would break accuracy and exceptions.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
