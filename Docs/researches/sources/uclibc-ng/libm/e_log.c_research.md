# Research: sources/uclibc-ng/libm/e_log.c

## Purpose

This file implements the core double natural logarithm using fdlibm normalization, argument reduction, and polynomial correction.

## Important APIs and Data Structures

The API is `double __ieee754_log(double x)`. Important constants include `ln2_hi`, `ln2_lo`, `Lg1` through `Lg7`, and bit-level exponent/significand extraction helpers.

## Control Flow

It rejects negative inputs and zero according to IEEE behavior, normalizes subnormals, extracts exponent `k`, reduces the significand around one, evaluates a polynomial in the reduced variable, and adds split `k*ln2` terms.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

High-risk areas are subnormal normalization, exact handling of `x == 1`, split `ln2` arithmetic, and invalid/divide-by-zero signaling for negative or zero inputs.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
