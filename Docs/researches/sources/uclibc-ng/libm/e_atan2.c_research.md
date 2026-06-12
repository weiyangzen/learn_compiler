# Research: sources/uclibc-ng/libm/e_atan2.c

## Purpose

This file implements double `atan2`, selecting the correct quadrant and handling IEEE special cases for zeros, infinities, and NaNs.

## Important APIs and Data Structures

The internal API is `double __ieee754_atan2(double y, double x)`. It uses constants for `pi`, `pi_lo`, `pi_o_2`, `pi_o_4`, and bit-derived sign/quadrant state.

## Control Flow

The function first handles NaNs and simple `x == 1` cases, classifies signed zeros and infinities, computes a quadrant code from sign bits, calls `atan(fabs(y/x))` for ordinary inputs, and then maps the result into the target quadrant with split-pi adjustments.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

Risks include signed-zero quadrant semantics, overflow/underflow in `y/x`, and preserving exact special-case results expected by C/POSIX tests.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
