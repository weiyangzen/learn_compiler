# Research: sources/newlib-cygwin/newlib/libm/common/log.c

## Purpose
`log.c` implements the non-obsolete double-precision natural logarithm function `log`.

## Important APIs/Data Structures
The public API is `double log(double x)`. It uses `struct log_data __log_data` for interval tables, split `ln2`, near-1 polynomial coefficients, and general polynomial coefficients. The helper `top16` reads exponent/sign bits.

## Control Flow
Inputs near 1.0 use a special polynomial around `x - 1` to improve accuracy and signed-zero behavior. Zero, negative, subnormal, infinity, and NaN inputs are classified before the general path. The general path normalizes `x = 2^k z`, selects a table interval, computes `r ~= z/c - 1`, combines `r + log(c) + k*ln2`, and evaluates a polynomial correction.

## Dependencies
Dependencies are `fdlibm.h`, `<math.h>`, `<stdint.h>`, `math_config.h`, `__log_data` from `log_data.c`, and error helpers `__math_divzero` and `__math_invalid`.

## Integration Points
`log` is included in `%C%_src`; `fdlibm.h` maps `__ieee754_log` to `log` under `!__OBSOLETE_MATH`. `pow.c` uses a separate pow-tuned log table, but follows the same style.

## Risks
Accuracy depends on matching `LOG_TABLE_BITS`, polynomial order, `HAVE_FAST_FMA`, and table data. The close-to-1 path has multiple compile-time polynomial shapes. Subnormal normalization and negative/NaN handling rely on raw IEEE bit layout.

## Test/Build Signals
Tests should cover `x == 1`, values near 1, zero, negative values, subnormals, infinities, NaNs, rounding modes, and broad ULP sweeps. Build signals include link with `log_data.c` and `math_err.c`.
