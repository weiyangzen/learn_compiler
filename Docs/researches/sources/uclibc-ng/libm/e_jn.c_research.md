# Research: sources/uclibc-ng/libm/e_jn.c

## Purpose

This file implements integer-order Bessel functions `jn` and `yn`, using recurrences and asymptotic choices based on `n` and `x`.

## Important APIs and Data Structures

Important APIs are `double __ieee754_jn(int n, double x)` and `double __ieee754_yn(int n, double x)`. It uses constants `invsqrtpi`, `two`, `one`, and calls lower-order Bessel functions and trigonometric helpers.

## Control Flow

`jn` normalizes negative orders and input signs, handles zero and special values, uses forward recurrence when `n <= x`, backward recurrence/scaling for small `x`, and asymptotic estimates for large `x`. `yn` handles its domain and uses forward recurrence from `y0` and `y1`.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

Recurrence stability is the central risk. Wrong branch thresholds can amplify error, and sign handling for negative `n` or negative `x` is easy to break.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
