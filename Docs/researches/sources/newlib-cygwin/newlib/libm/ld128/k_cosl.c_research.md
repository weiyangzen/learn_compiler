# Research: sources/newlib-cygwin/newlib/libm/ld128/k_cosl.c

## Purpose
Implements the ld128 kernel `__kernel_cosl()` for cosine on already reduced arguments.

## Important APIs/Data Structures
Uses a degree-24 even polynomial with coefficients `C1` through `C12`, plus compensated reconstruction around `1 - x*x/2`.

## Control Flow
Computes `z = x*x`, evaluates the polynomial tail, forms `hz = 0.5*z`, then returns a compensated sum including the correction for the low input part `y`.

## Dependencies
Includes `<math.h>` and `../ld/math_private.h`.

## Integration Points
Called by ld128 `sinl`, `cosl`, `tanl`-adjacent reductions, `sinpil`, `cospil`, and reflection helpers that need reduced-argument cosine.

## Risks
Assumes `x + y` lies in the kernel domain around `[-pi/4, pi/4]`. Passing unreduced inputs or disturbing coefficient rounding will degrade accuracy.

## Test/Build Signals
Tests should compare reduced-domain cosine against high precision, including `x = 0`, endpoints near `+/-pi/4`, and cases with nonzero low part `y`.
