# Research: sources/uclibc-ng/libm/e_hypot.c

## Purpose

This file implements overflow-resistant and underflow-resistant double hypotenuse `sqrt(x*x + y*y)`.

## Important APIs and Data Structures

The API is `double __ieee754_hypot(double x, double y)`. It uses exponent-word comparisons, scaling constants, and calls `sqrt` after arranging `a >= b`.

## Control Flow

It orders operands by magnitude, handles infinities and NaNs, scales huge or tiny inputs into a safe exponent range, uses algebraic rearrangements to avoid destructive cancellation, then rescales the final square root.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

Scaling thresholds and operand ordering are the main risks. A naive replacement would overflow for large finite inputs or underflow for tiny finite pairs.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
