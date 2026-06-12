# Research: sources/newlib-cygwin/newlib/libm/ld80/k_cosl.c

## Purpose
Implements the 80-bit reduced-domain cosine kernel `__kernel_cosl`.

## Important APIs/data structures
The internal API is `__kernel_cosl(long double x, long double y)`. Coefficients `C1...C7` approximate cosine on `[-pi/4, pi/4]`, with x86-specific split constants for `C1`.

## Control flow
The kernel computes `z = x*x`, evaluates the polynomial tail, forms `hz = 0.5*z`, and returns a compensated `1 - z/2 + z*r - x*y`.

## Dependencies
Depends on `math.h` and `math_private.h`.

## Integration points
Called by `sinl`, gamma reflection helpers, and pi-scaled trig functions.

## Risks
Coefficient precision and x86 split constants are tuned for ld80. The compensated expression should not be simplified without accuracy testing.

## Test/build signals
Reduced-domain cosine tests should cover zero, interval endpoints, nonzero tail `y`, and x86 builds.
