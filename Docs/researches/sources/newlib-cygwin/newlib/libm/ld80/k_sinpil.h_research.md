# Research: sources/newlib-cygwin/newlib/libm/ld80/k_sinpil.h

## Purpose
Provides an inline ld80 helper for evaluating `sin(pi*x)` on reduced fractional arguments.

## Important APIs/data structures
The key API is `static inline long double __kernel_sinpil(long double x)`. It relies on including-file `pi_hi`/`pi_lo` and calls `__kernel_sinl`.

## Control flow
The helper splits `x` to a float high component, computes split-pi products, normalizes the high/low result with `_2sumF`, and evaluates the sine kernel with tail support.

## Dependencies
Requires `_2sumF`, `__kernel_sinl`, and local pi split constants.

## Integration points
Included by `s_cospil.c` and `s_sinpil.c` for pi-scaled trig implementations.

## Risks
Implicit dependencies make the header non-standalone. The float split is chosen for ld80 and differs from quad.

## Test/build signals
Tests should exercise `sinpil` and `cospil` branches that route through this helper, including quarter and half offsets.
