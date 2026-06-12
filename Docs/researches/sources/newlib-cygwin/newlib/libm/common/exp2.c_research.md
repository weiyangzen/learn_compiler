# Research: sources/newlib-cygwin/newlib/libm/common/exp2.c

## Purpose
`exp2.c` implements the non-obsolete double-precision base-2 exponential function `exp2`.

## Important APIs/Data Structures
The public API is `double exp2(double x)`. It uses the shared `__exp_data` table, `exp2_shift`, and `exp2_poly` coefficients, plus local helpers `specialcase` and `top12`.

## Control Flow
The function classifies tiny, large, infinite, and NaN inputs. Normal inputs are reduced as `x = k/N + r`, with `2^(k/N)` supplied by the shared exp table and `2^r - 1` approximated by a polynomial. Extreme exponent results are routed through `specialcase` for overflow and subnormal handling.

## Dependencies
Dependencies are `fdlibm.h`, `<math.h>`, `<stdint.h>`, `math_config.h`, `__exp_data` from `exp_data.c`, and double-precision math error helpers.

## Integration Points
`exp2` is part of `%C%_src` in `common/Makefile.inc`. It shares table infrastructure with `exp` and the exponential half of `pow`.

## Risks
Thresholds around `-1075`, `928`, and `1024` encode IEEE double limits and must match the table scaling. Polynomial order macros must align with the table data. Underflow behavior depends on `WANT_ROUNDING` and errno configuration.

## Test/Build Signals
Tests should cover powers near integers, overflow/underflow boundaries, subnormal outputs, infinities, NaNs, and different rounding modes. Build signals include `!__OBSOLETE_MATH` compilation and successful link with `exp_data.c`.
