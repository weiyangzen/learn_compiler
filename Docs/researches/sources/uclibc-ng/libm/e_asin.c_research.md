# Research: sources/uclibc-ng/libm/e_asin.c

## Purpose

This file implements the IEEE double arcsine kernel `__ieee754_asin` using polynomial approximation and half-angle reductions.

## Important APIs and Data Structures

Important data includes coefficients `pS*`, `qS*`, `pio2_hi`, `pio2_lo`, `pio4_hi`, and bit-level high/low words. The API is `double __ieee754_asin(double x)`.

## Control Flow

It handles `|x| >= 1` as exact endpoints or invalid, returns `x` for tiny values while allowing inexact behavior, evaluates a rational approximation for `|x| < 0.5`, and uses `sqrt((1-|x|)/2)` reductions for larger magnitudes before restoring the sign.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

The high-risk areas are endpoint accuracy, preserving signed results for tiny values, and split-constant arithmetic that avoids cancellation in the `|x| > 0.5` branch.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
