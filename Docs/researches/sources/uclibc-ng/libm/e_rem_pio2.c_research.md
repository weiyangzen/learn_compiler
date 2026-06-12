# Research: sources/uclibc-ng/libm/e_rem_pio2.c

## Purpose

This file implements high-precision argument reduction modulo `pi/2` for trigonometric functions.

## Important APIs and Data Structures

The internal API is `__ieee754_rem_pio2(double x, double y[2])` (defined in this file after constant tables). Important data includes `two_over_pi`, `npio2_hw`, split `pio2_*` constants, and scratch chunks passed to `__kernel_rem_pio2`.

## Control Flow

For small and medium arguments it uses fast table and split-constant reductions, storing the remainder in `y[0]` and `y[1]`. For very large arguments it decomposes the input into 24-bit chunks and delegates multi-precision reduction to `__kernel_rem_pio2`, returning the quadrant count.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

Risks include quadrant off-by-one errors, cancellation around multiples of `pi/2`, and table/chunk precision. Every trig function using this reducer inherits its mistakes.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
