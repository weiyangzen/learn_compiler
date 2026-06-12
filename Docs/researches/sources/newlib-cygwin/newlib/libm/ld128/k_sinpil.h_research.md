# Research: sources/newlib-cygwin/newlib/libm/ld128/k_sinpil.h

## Purpose
Provides an inline helper for evaluating `sin(pi*x)` on small reduced quad inputs.

## Important APIs/data structures
The key API is `static inline long double __kernel_sinpil(long double x)`. It consumes `pi_hi` and `pi_lo` from the including file and calls `__kernel_sinl`.

## Control flow
The helper splits `x` into double high and long double low parts, multiplies by a split pi, normalizes with `_2sumF`, and calls the sine kernel with a low-tail argument.

## Dependencies
Requires `_2sumF`, `__kernel_sinl`, and including-file definitions of `pi_hi` and `pi_lo`.

## Integration points
Included by `s_sinpil.c` and `s_cospil.c`.

## Risks
Implicit header dependencies can break if included outside the intended translation units. The double split is selected for quad precision and should not be generalized blindly.

## Test/build signals
Build should catch missing pi constants or kernels. Runtime tests should cover fractional arguments in each `sinpil`/`cospil` reduction branch.
