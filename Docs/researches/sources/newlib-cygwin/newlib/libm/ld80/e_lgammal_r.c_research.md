# Research: sources/newlib-cygwin/newlib/libm/ld80/e_lgammal_r.c

## Purpose
Implements `lgammal_r(long double, int *)` for 80-bit extended precision.

## Important APIs/data structures
The exported API is `lgammal_r`. Internal `sin_pil()` supports reflection. Coefficients are stored as `union IEEEl2bits` constants via `LD80C` macros, grouped by approximation interval.

## Control flow
The function handles NaN/Inf, enters the FP wrapper, processes zero/tiny inputs, detects negative integer poles, and applies reflection for negative non-integers. Positive arguments use interval-specific approximations for `x < 2`, `2 <= x < 8`, asymptotic expansion for medium-large inputs, and `x*(logl(x)-1)` for very large values.

## Dependencies
Depends on `fpmath.h`, `math.h`, `math_private.h`, optional `<ieeefp.h>` on i386, `logl`, `fabsl`, and trig kernels.

## Integration points
Public reentrant log-gamma backend for ld80 libm; related to `tgammal` and any wrapper that needs sign of gamma.

## Risks
The file uses explicit integer-bit checks for ld80, such as `lx == 0x8000...` for exact 1/2 cases. Pole detection and sign handling in reflection are fragile.

## Test/build signals
Tests should cover `x = 1`, `x = 2`, tiny positive/negative values, negative poles, reflection sign changes, approximation interval boundaries, NaN/Inf, and i386 builds.
