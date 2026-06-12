# Research: sources/newlib-cygwin/newlib/libm/ld/scalblnl.c

## Purpose
Provides `scalblnl(long double, long)`, scaling a long double by an integral power of two while clamping the exponent argument to an `int` range suitable for `scalbnl`.

## Important APIs/data structures
The exported API is `scalblnl`. Local macros `NMAX` and `NMIN` clamp `long n` to `65536` and `-65536`. Disabled FreeBSD `scalbln` and `scalblnf` variants remain under `#if 0`.

## Control flow
The function has a single return expression: it clamps `n` to the configured range, casts to `int`, and calls `scalbnl(x, clamped_n)`.

## Dependencies
Depends only on `math.h` for `scalbnl`.

## Integration points
Newlib supplies `scalbln` and `scalblnf` elsewhere, so this file intentionally contributes only the long double variant.

## Risks
The chosen clamp range controls overflow/underflow signaling behavior through `scalbnl`. If target `int` or exponent ranges differ, hard-coded limits may be conservative but should remain safe.

## Test/build signals
Build should verify no duplicate `scalbln`/`scalblnf` symbols appear. Tests should cover large positive and negative `n`, zero, infinities, NaNs, and finite normal/subnormal values.
