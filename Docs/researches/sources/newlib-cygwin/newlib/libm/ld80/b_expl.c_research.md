# Research: sources/newlib-cygwin/newlib/libm/ld80/b_expl.c

## Purpose
Provides the Berkeley-style helper `__exp__D(long double x, long double c)` for computing `exp(x+c)` with extra precision in ld80 gamma code.

## Important APIs/Data Structures
Defines ld80 constants via `LD80C`, polynomial coefficients `p1` through `p7`, split `ln2hi`/`ln2lo`, `lnhuge`, `lntiny`, and `invln2`.

## Control Flow
NaN returns itself. Finite inputs inside overflow/underflow bounds are reduced by an integer multiple of `ln2`, evaluated with a rational correction polynomial, and reconstructed with `ldexpl`. Too-small finite inputs underflow; too-large finite inputs overflow.

## Dependencies
Includes `../ld/fpmath.h` and `../ld/math_private.h`; uses `copysignl`, `isfinite`, and `ldexpl`.

## Integration Points
Used by ld80 `b_tgammal.c` to exponentiate split high/low log-gamma results from `large_gam()`.

## Risks
This is not a public `expl`; it assumes `|c| < |x|` with no overlap. Incorrect caller splitting can lose precision.

## Test/Build Signals
Tests should exercise `tgammal` large positive arguments that pass through this helper, plus direct helper-level comparisons if exposed in unit tests.
