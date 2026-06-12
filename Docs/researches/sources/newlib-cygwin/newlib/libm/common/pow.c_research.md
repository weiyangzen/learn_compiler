# Research: sources/newlib-cygwin/newlib/libm/common/pow.c

## Purpose
`pow.c` implements the non-obsolete double-precision power function `pow(x, y)`.

## Important APIs/Data Structures
The public API is `double pow(double x, double y)`. Internal helpers include `top12`, `log_inline`, `specialcase`, `exp_inline`, `checkint`, and `zeroinfnan`. It consumes `__pow_log_data` for logarithm approximation and `__exp_data` for exponential reconstruction.

## Control Flow
The function first handles special cases for zero, infinity, NaN, negative bases, tiny exponents, and huge exponents. Negative finite bases require `checkint(y)` to determine whether the result is invalid, positive, or negative. The normal path computes a high/low precision approximation of `log(abs(x))`, multiplies by `y` with FMA or split arithmetic, and then calls `exp_inline` with an optional sign bias.

## Dependencies
Dependencies are `fdlibm.h`, `<math.h>`, `<stdint.h>`, `math_config.h`, `__pow_log_data` from the pow log data source, `__exp_data` from `exp_data.c`, and error helpers from `math_err.c`.

## Integration Points
`pow` is in the common double source list and is mapped to `__ieee754_pow` by `fdlibm.h` when obsolete wrappers are disabled. It shares the exponential table infrastructure with `exp` and uses a pow-specific logarithm table for better combined error bounds.

## Risks
`pow` has many externally visible edge cases: signed zero, negative bases with non-integer exponents, odd/even integer exponents, huge exponents, and NaN signaling behavior. Accuracy depends on synchronized pow-log and exp tables. FMA and non-FMA paths must be tested separately.

## Test/Build Signals
Tests should cover all C/POSIX special cases, errno behavior for divide-by-zero and invalid inputs, negative-base integer classification, overflow/underflow thresholds, and ULP sweeps against a high-precision reference. Build signals include successful link with `pow_log_data`, `exp_data`, and `math_err`.
