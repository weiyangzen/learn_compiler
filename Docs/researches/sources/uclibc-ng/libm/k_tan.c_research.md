# Research: sources/uclibc-ng/libm/k_tan.c

## Purpose

This file implements the fdlibm kernel tangent and negative reciprocal tangent for reduced double arguments.

## Important APIs and Data Structures

The API is `double __kernel_tan(double x, double y, int iy)`. Coefficient array `T[]` drives the tangent polynomial, and `iy` selects either `tan(x+y)` or `-1/tan(x+y)`.

## Control Flow

It handles tiny inputs, splits larger reduced arguments around `0.6744`, evaluates odd/even polynomial components, combines the low-order tail, and returns either the tangent or transformed reciprocal result for quadrant handling.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

It is called after argument reduction by public `tan` and sometimes cotangent-style internal transformations. The `iy` convention is part of the integration contract with reducers and wrappers.

## Risks

Risks include reciprocal cancellation, quadrant sign mistakes through `iy`, and using the kernel beyond `|x| <= pi/4`.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
