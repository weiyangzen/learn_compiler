# Research: sources/newlib-cygwin/newlib/libm/ld128/e_lgammal_r.c

## Purpose
Implements `lgammal_r(long double x, int *signgamp)` for 113-bit long double, returning log-gamma magnitude while reporting the gamma sign.

## Important APIs/Data Structures
Uses many polynomial/rational coefficient families for ranges near `1`, near the minimum point `tc`, `(2,3]`, and Stirling-style large `x`. The local `sin_pil()` supports reflection for negative arguments. Layout access uses `EXTRACT_LDBL128_WORDS`.

## Control Flow
The function handles NaN/Inf, zero/tiny values, and negative integers first. Negative non-integers use reflection with `sin_pil()` and later compute `nadj - r`. Positive ranges are split into `x < 2`, `2 <= x < 8`, `8 <= x < 2**119`, and huge values, each using the appropriate approximation.

## Dependencies
Depends on `../ld/fpmath.h`, `math.h`, `../ld/math_private.h`, `logl`, `fabsl`, and trigonometric kernels used by `sin_pil()`.

## Integration Points
Provides the reentrant log-gamma backend used by public gamma/log-gamma wrappers and shares ld128 sine/cosine kernels for reflection accuracy.

## Risks
Pole detection for negative integers depends on exact exponent/significand interpretation. The numerous approximation ranges create risk at thresholds such as `tc`, `2`, `8`, and tiny cutoffs.

## Test/Build Signals
Tests should cover `x = 1`, `2`, tiny positive/negative values, negative poles, reflection sign changes, transition thresholds, large Stirling cases, NaNs/Infs, and agreement with `signgamp`.
