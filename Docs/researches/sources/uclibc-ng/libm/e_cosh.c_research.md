# Research: sources/uclibc-ng/libm/e_cosh.c

## Purpose

This file implements double hyperbolic cosine `__ieee754_cosh` with magnitude-based paths for accuracy and overflow control.

## Important APIs and Data Structures

The API is `double __ieee754_cosh(double x)`. Important constants include `one`, `half`, `huge`, and threshold bit patterns for `log(2)`, `22`, overflow boundary, and infinity/NaN.

## Control Flow

It works with `|x|`, returns near one for tiny inputs, uses `expm1` below `log(2)`, `(exp(x)+1/exp(x))/2` for moderate values, `exp(x)/2` below the overflow threshold, and scaled exponential logic near the maximum finite range.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

Risks include overflow threshold drift, accidental sign dependence despite cosh being even, and loss of precision for small inputs if the `expm1` path is changed.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
