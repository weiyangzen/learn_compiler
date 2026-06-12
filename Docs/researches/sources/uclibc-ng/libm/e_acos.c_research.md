# Research: sources/uclibc-ng/libm/e_acos.c

## Purpose

This file implements the IEEE double arccosine kernel `__ieee754_acos` using fdlibm range reductions and rational approximations.

## Important APIs and Data Structures

Important data includes polynomial constants `pS*`, `qS*`, `pio2_hi`, `pio2_lo`, and bit-level inspection of `x`. The exported internal API is `double __ieee754_acos(double x)`.

## Control Flow

The function classifies `|x|` by exponent bits. It handles `|x| >= 1` as exact endpoints or NaN, uses `acos(x) = pi/2 - asin(x)` style reduction for small `|x|`, and uses square-root transformations near `+1` and `-1` to maintain precision.

## Dependencies

These fdlibm-derived sources depend on `math.h`, `math_private.h`, IEEE-754 double layout helpers such as `GET_HIGH_WORD`, `GET_LOW_WORD`, `EXTRACT_WORDS`, `INSERT_WORDS`, and companion libm kernels or wrappers declared in the same library.

## Integration Points

The file provides an internal `__ieee754_*` or `__kernel_*` routine used by public libm wrappers. Wrapper files handle user-visible errno/matherr policy while these routines focus on IEEE behavior and numerical approximation.

## Risks

Risks are concentrated near `x = +/-1`, where cancellation and split constants matter. Incorrect word extraction or polynomial ordering can create large ulp errors or wrong invalid handling for out-of-domain inputs.

## Test and Build Signals

Signals include successful libm compilation, fdlibm conformance vectors, ulp/regression tests against known libm results, and edge-case tests for signed zero, subnormal inputs, infinities, NaNs, and domain boundaries.
