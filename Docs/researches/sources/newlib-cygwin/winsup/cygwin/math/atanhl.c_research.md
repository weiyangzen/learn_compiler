# Research: sources/newlib-cygwin/winsup/cygwin/math/atanhl.c

Purpose: Implements long-double inverse hyperbolic tangent with explicit domain/range error behavior and a `log1p` formula for small-input precision.

Important APIs/data structures: Exports `long double atanhl(long double x)`. Uses `isnan`, `fabsl`, `errno`, `ERANGE`, `EDOM`, `INFINITY`, `nanl`, and `__fast_log1pl`.

Control flow: NaN is returned unchanged. If `|x| == 1`, it sets `errno = ERANGE` and returns signed infinity. If `|x| > 1`, it sets `errno = EDOM` and returns NaN. Otherwise it computes `0.5 * log1p((2*z)/(1-z))` on `z = |x|` and reapplies the original sign.

Dependencies: Includes `<math.h>`, `<errno.h>`, and `fastmath.h`.

Integration points: Provides the `atanhl` long-double math symbol and supports higher-level inverse hyperbolic or complex functions.

Risks: Boundary behavior near `|x| == 1` is sensitive to rounding. The sign restoration uses `x >= 0`, so signed negative zero behavior should be checked. Error handling must match platform libm expectations.

Test/build signals: Tests should cover `0`, signed zero, small values, values just below/at/above 1 in magnitude, NaN, infinities, `errno`, and high-precision accuracy.
