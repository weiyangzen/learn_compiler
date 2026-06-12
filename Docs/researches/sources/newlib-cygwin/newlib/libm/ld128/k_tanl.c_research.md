# Research: sources/newlib-cygwin/newlib/libm/ld128/k_tanl.c

## Purpose
Implements the quad-precision reduced-domain tangent kernel `__kernel_tanl`.

## Important APIs/data structures
The internal API is `__kernel_tanl(long double x, long double y, int iy)`. Coefficients `T3...T57` approximate tangent on a reduced domain, while `pio4` and `pio4lo` support remapping arguments near `pi/4`.

## Control flow
The kernel converts the historical `iy` convention, optionally remaps arguments with `|x| >= 0.67434` using `pi/4 - x`, evaluates odd/even polynomial groups, and returns either tangent or accurately computed negative reciprocal depending on `iy`.

## Dependencies
Depends on `math.h`, `math_private.h`, and `fabsl`.

## Integration points
Used by public `tanl` after wrapper-level argument reduction.

## Risks
Near-pole reciprocal computation is sensitive and uses split rounding through `0x1p32`. The file comments indicate the original interface recovery and sign handling are imperfect for `-0`.

## Test/build signals
Tests should focus on reduced inputs near `0`, near `0.67434`, near `pi/4`, reciprocal branch accuracy, and signed-zero behavior.
