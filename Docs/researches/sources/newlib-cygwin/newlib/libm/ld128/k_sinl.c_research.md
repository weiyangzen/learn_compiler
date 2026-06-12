# Research: sources/newlib-cygwin/newlib/libm/ld128/k_sinl.c

## Purpose
Implements the quad-precision reduced-domain sine kernel `__kernel_sinl`.

## Important APIs/data structures
The internal API is `__kernel_sinl(long double x, long double y, int iy)`. Coefficients `S1...S12` approximate `sin(x)/x` on the reduced interval; `iy` indicates whether a low-order tail `y` is present.

## Control flow
The kernel computes `z = x*x`, `v = z*x`, evaluates the polynomial tail, and returns either `x + v*(...)` for no tail or a compensated expression incorporating `y`.

## Dependencies
Depends on `math.h` and `../ld/math_private.h`.

## Integration points
Called by `sinl`, `sinpil`, `cospil`, and gamma reflection code after argument reduction.

## Risks
The split handling for `y` protects precision after argument reduction. Polynomial degree and coefficient precision are tuned for 113-bit long double.

## Test/build signals
Tests should cover reduced interval endpoints, tiny `x`, nonzero tail `y`, and public callers that route through all quadrants.
