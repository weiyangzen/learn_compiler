# Research: sources/newlib-cygwin/newlib/libm/ld80/s_erfl.c

## Purpose
Implements 80-bit `erfl` and `erfcl` using rational approximations over multiple magnitude ranges.

## Important APIs/data structures
Exports `erfl` and `erfcl`. Coefficients are stored as `LD80C` union constants and grouped into small, middle, and asymptotic ranges: `pp/qq`, `pa/qa`, `ra/sa`, `rb/sb`, and `rc/sc`. `tiny` preserves underflow/inexact side effects.

## Control flow
Both functions special-case NaN/Inf, then use small-argument rational approximations below `0.84375`, an approximation around `1` below `1.25`, and erfc-style exponential tails for larger values. `erfl` saturates near `|x| >= 7`; `erfcl` has additional handling through `|x| < 108` and final underflow/saturation.

## Dependencies
Depends on `float.h`, `fpmath.h`, `math.h`, `math_private.h`, optional i386 `<ieeefp.h>`, and `expl`.

## Integration points
Provides public error-function symbols for ld80 libm and relies on the ld80 exponential implementation.

## Risks
Tail computations can underflow or lose precision if exponential splitting changes. Coefficients and thresholds are ld80-specific and lower degree than ld128.

## Test/build signals
Tests should cover NaN/Inf, tiny inputs, sign symmetry, thresholds `0.84375`, `1.25`, `2.85715`, `7`, `108`, and complement behavior for positive and negative inputs.
