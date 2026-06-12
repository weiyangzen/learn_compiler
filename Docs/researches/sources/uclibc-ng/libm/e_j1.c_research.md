# Research: sources/uclibc-ng/libm/e_j1.c

## Purpose

This file implements order-one Bessel functions `j1` and `y1` with small-argument rational forms and large-argument asymptotic corrections.

## Important APIs and Data Structures

Important APIs are `double __ieee754_j1(double x)`, `double __ieee754_y1(double x)`, and static helpers `pone` and `qone`. Coefficient tables `U0`, `V0`, `pr*`, `ps*`, `qr*`, and `qs*` drive approximations.

## Control Flow

It handles special values, applies odd symmetry for `j1`, uses rational approximations for small and moderate magnitudes, and switches to sine/cosine asymptotic forms for large magnitudes. `y1` rejects nonpositive inputs according to libm domain rules.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

Risks include preserving `j1` sign symmetry, `y1` pole/domain behavior at zero and negative inputs, and choosing the correct approximation interval.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
