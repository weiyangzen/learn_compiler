# Research: sources/newlib-cygwin/newlib/libm/ld80/b_logl.c

## Purpose
Provides `__log__D(long double x)`, an extra-precision log helper returning a two-part `struct Double` result for ld80 gamma calculations.

## Important APIs/Data Structures
Defines `N = 128`, log table heads/tails, polynomial coefficients `A1` through `A4`, and returns `struct Double { double a; double b; }` style data from `math_private.h`.

## Control Flow
Normalizes `x` with `frexpl`, chooses a nearby table point `F`, evaluates a reduced logarithm polynomial, folds in table and exponent log components, then rounds the high part to `float` and stores the residual in `b`.

## Dependencies
Includes long-double math private infrastructure and uses `frexpl`, `ilogbl`, and `ldexpl`.

## Integration Points
Used by `b_tgammal.c` large-argument gamma code, where preserving a split log value improves the final exponential reconstruction.

## Risks
The helper assumes positive finite input. The unusual high part rounded to `float` is intentional and must match the downstream extra-precision exponential contract.

## Test/Build Signals
Tests should indirectly validate through `tgammal` for large finite inputs; direct tests should compare `a + b` to high-precision `log(x)` across binade and table boundaries.
