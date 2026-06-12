# Research: sources/uclibc-ng/libm/cexp.c

## Purpose

This file implements complex exponential entry points for double, float, and long double complex values using the identity `exp(x + iy) = exp(x) * (cos(y) + i sin(y))`.

## Important APIs and Data Structures

Important APIs are `cexp`, `cexpf`, and `cexpl`, each returning the matching complex type. The data path uses `__real__` and `__imag__`, temporary `r_exp`, and the real functions `exp`, `cos`, `sin` plus float/long-double variants.

## Control Flow

Each function computes the real exponential of the input's real component, multiplies it by cosine of the imaginary component for the result real part, and by sine of the imaginary component for the result imaginary part. Hidden-symbol declarations expose the implementations inside libm.

## Dependencies

It depends on `<features.h>`, `<math.h>`, `<complex.h>`, and the availability of real trigonometric/exponential functions for all enabled precisions.

## Integration Points

The complex exponential wrappers integrate C99 complex APIs with existing scalar libm kernels. Overflow, underflow, NaN, and infinity behavior is inherited from the scalar `exp`, `sin`, and `cos` implementations.

## Risks

This direct formula can overflow or lose special-case fidelity for very large real or imaginary parts compared with more elaborate implementations. The long-double function calls `expl`, `cosl`, and `sinl`, so platform long-double support is part of the risk surface.

## Test and Build Signals

Signals are libm builds with complex enabled and tests for Euler identity cases, pure-real inputs, pure-imaginary inputs, large real values, NaNs, and infinities across `cexp`, `cexpf`, and `cexpl`.
