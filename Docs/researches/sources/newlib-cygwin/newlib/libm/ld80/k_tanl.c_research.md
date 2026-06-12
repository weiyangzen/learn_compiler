# Research: sources/newlib-cygwin/newlib/libm/ld80/k_tanl.c

## Purpose
Implements the 80-bit reduced-domain tangent kernel `__kernel_tanl`.

## Important APIs/data structures
The internal API is `__kernel_tanl(long double x, long double y, int iy)`. Coefficients `T3...T33` approximate tangent; x86 builds split leading coefficients and `pi/4` constants.

## Control flow
The function remaps arguments near `pi/4`, evaluates odd/even polynomial groups, and returns either tangent or an accurate negative reciprocal depending on `iy`.

## Dependencies
Depends on `math.h`, `math_private.h`, and `fabsl`.

## Integration points
Called by shared `tanl` after argument reduction.

## Risks
Sign handling comments note possible issues for `-0`. Reciprocal computation near tangent poles is sensitive to rounding and split operations.

## Test/build signals
Tests should cover reduced-domain endpoints, `iy` reciprocal branch, values near `0.67434`, near `pi/4`, and signed-zero behavior.
