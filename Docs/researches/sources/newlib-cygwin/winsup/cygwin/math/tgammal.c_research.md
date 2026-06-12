# Research: sources/newlib-cygwin/winsup/cygwin/math/tgammal.c

## Purpose
`tgammal.c` implements the long-double gamma function. It combines rational approximations for moderate values, special reciprocal-gamma approximations near zero, recurrence to shift arguments into stable ranges, Stirling's formula for large positive values, and the reflection formula for large negative non-integers.

## Important APIs/Data Structures
- `long double tgammal(long double x)` is the C99 public entry point.
- `long double __tgammal_r(long double x, int *sgngaml)` computes the value and reports the sign separately.
- `static long double stirf(long double x)` evaluates the Stirling approximation.
- Coefficient tables `P`, `Q`, `STIR`, `S`, and `SN` are selected by `UNK`, `IBMPC`, or `MIEEE` representation macros.
- Constants include `MAXGAML`, `MAXSTIR`, and `SQTPI`.

## Control Flow
`tgammal()` calls `__tgammal_r()` with a local sign variable. The reentrant helper handles NaN, infinities, and zero first. For `abs(x) > 13`, it either uses `stirf(x)` for positive inputs or uses the reflection formula for negative non-integers, rejecting negative integers as singularities and checking overflow thresholds. For smaller magnitudes, it uses recurrence: decrementing `x >= 3` while multiplying `z`, incrementing negative values while dividing by `x`, using a small-`x` reciprocal-gamma path for `abs(x) <= 0.03125`, shifting `x` into `[2,3)`, and then evaluating `P/Q` around `x - 2`.

## Dependencies
- `cephes_mconf.h` supplies long-double constants, `uLD`, `polevll()`, `mtherr()`, error codes, and optional macros for NaN/infinity support.
- Uses long-double math functions such as `isnanl`, `isfinite`, `copysignl`, `fabsl`, `floorl`, `sinl`, `expl`, and `powl`.
- `_SET_ERRNO`, `EDOM`, and `ERANGE` model libm error signaling when enabled.

## Integration Points
- Provides the C99 `tgammal` libm function and a reusable sign-reporting helper.
- Shares Cephes coefficient conventions and error reporting with neighboring long-double math sources.
- Depends on representation-specific coefficient tables matching the platform long-double layout.

## Risks
- Gamma has poles at zero and negative integers; missed integer detection would produce invalid finite results.
- The reflection path is sensitive to `sinl(PIL * z)` near zeros and can amplify argument-reduction errors.
- Overflow thresholds rely on `MAXGAML`, `MAXNUML`, and `INFINITYL` configuration.
- Coefficient-table type inconsistency would be severe; the `MIEEE` `S` declaration differs from the other `uLD` tables.
- `_SET_ERRNO` and `mtherr()` behavior may vary with build configuration.

## Test/Build Signals
- Tests should cover positive integers and half-integers, small positive and negative inputs, negative non-integers, negative integers, zero signs, NaN, infinities, and overflow.
- Accuracy should be checked near recurrence boundaries at `0.03125`, `2`, `3`, and `13`.
- Builds should exercise the selected coefficient representation and optional `NANS`/`INFINITIES` branches.
- Error tests should verify `EDOM` for singularities and `ERANGE` for overflow where errno support is active.
