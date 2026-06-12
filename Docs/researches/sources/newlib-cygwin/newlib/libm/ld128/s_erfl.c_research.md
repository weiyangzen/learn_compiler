# Research: sources/newlib-cygwin/newlib/libm/ld128/s_erfl.c

## Purpose
Implements quad-precision `erfl` and `erfcl` using interval-specific rational approximations and exponential tails.

## Important APIs/data structures
Exports `erfl(long double)` and `erfcl(long double)`. Coefficient groups `pp/qq`, `pa/qa`, `ra/sa`, `rb/sb`, and additional tail coefficients approximate different magnitude ranges. `tiny` is volatile to preserve underflow/inexact behavior.

## Control flow
Both functions special-case NaN/infinity. For small `|x|`, they use a power-series/rational approximation. Around `|x| < 1.25`, they approximate around `erx`. For larger finite values, they evaluate erfc-style asymptotic rational terms and exponentials, with saturation for very large magnitudes.

## Dependencies
Depends on `float.h`, `fpmath.h`, `math.h`, `math_private.h`, `expl`, and long double word extraction.

## Integration points
Provides public error-function symbols included by the `ld128` build list.

## Risks
Many interval thresholds interact with underflow and cancellation. `erfcl` is especially sensitive for positive large `x`, where subtractive forms must be avoided.

## Test/build signals
Tests should cover NaN/Inf, tiny inputs, thresholds `0.84375`, `1.25`, `2.85715`, larger tail thresholds, sign symmetry for `erfl`, and complement behavior for `erfcl`.
