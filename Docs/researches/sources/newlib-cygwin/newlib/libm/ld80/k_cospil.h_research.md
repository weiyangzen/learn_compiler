# Research: sources/newlib-cygwin/newlib/libm/ld80/k_cospil.h

## Purpose
Provides an inline ld80 helper for evaluating `cos(pi*x)` after high-level pi-scaled argument reduction.

## Important APIs/data structures
The key API is `static inline long double __kernel_cospil(long double x)`. It uses `pi_hi`/`pi_lo` supplied by the including source and calls `__kernel_cosl`.

## Control flow
The helper splits `x` to a float high part, computes high/low products with split pi, normalizes using `_2sumF`, and evaluates cosine.

## Dependencies
Requires `_2sumF`, `__kernel_cosl`, and visible `pi_hi`/`pi_lo` constants.

## Integration points
Included by `s_cospil.c` and pi-sine implementations.

## Risks
Implicit dependencies and float splitting are ld80-specific. Including this header in a different precision context would be wrong.

## Test/build signals
Build catches missing local constants. Runtime validation should exercise fractional pi-scaled branches in `cospil`.
