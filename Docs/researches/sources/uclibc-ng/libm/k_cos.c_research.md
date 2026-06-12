# Research: sources/uclibc-ng/libm/k_cos.c

## Purpose

This file implements the fdlibm kernel cosine approximation for inputs already reduced to a small interval around zero.

## Important APIs and Data Structures

The API is `double __kernel_cos(double x, double y)`. Polynomial coefficients `C1` through `C6` approximate cosine; `y` carries the tail from argument reduction.

## Control Flow

It computes `cos(x+y)` for `|x| <= pi/4`, using a direct `1 - x*x/2 + polynomial` form for small values and a rearranged form with `qx` for larger reduced arguments to reduce cancellation.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

It is called by public `cos`, `sin`, and tangent-related paths after `__ieee754_rem_pio2` or equivalent reducers split the input into head/tail pieces.

## Risks

Risks include assuming unreduced input, losing the `y` tail correction, and cancellation in the `1 - x*x/2` term. Accuracy depends on being called only within its intended interval.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
