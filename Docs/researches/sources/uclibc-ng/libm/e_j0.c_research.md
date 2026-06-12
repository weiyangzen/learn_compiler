# Research: sources/uclibc-ng/libm/e_j0.c

## Purpose

This file implements order-zero Bessel functions `j0` and `y0` using fdlibm rational approximations and asymptotic expansions.

## Important APIs and Data Structures

Important APIs are `double __ieee754_j0(double x)`, `double __ieee754_y0(double x)`, and static helpers `pzero` and `qzero`. Coefficient tables `pR*`, `pS*`, `qR*`, and `qS*` cover different reciprocal-argument intervals.

## Control Flow

The functions classify NaNs/infinities and small arguments, use polynomial/rational approximations near zero, and for large arguments combine sine/cosine phases with `pzero`/`qzero` asymptotic corrections. `y0` also handles negative and zero domain cases.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

Risks include interval-selection mistakes in helper tables, domain behavior for `y0(x <= 0)`, and cancellation around zeros of the Bessel functions.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
