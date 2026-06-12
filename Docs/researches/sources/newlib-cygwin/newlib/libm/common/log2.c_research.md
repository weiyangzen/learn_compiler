# Research: sources/newlib-cygwin/newlib/libm/common/log2.c

## Purpose
`log2.c` implements the non-obsolete double-precision base-2 logarithm function.

## Important APIs/Data Structures
The public API is `double (log2)(double x)`, written with parentheses to avoid macro interference. It uses `struct log2_data __log2_data`, including interval tables, inverse ln2 splits, near-1 polynomial coefficients, and general polynomial coefficients.

## Control Flow
Values close to 1.0 use a dedicated `log2(1+r)` polynomial. Special inputs handle zero as division by zero, infinity as itself, and negative/NaN values as invalid. Normal values are decomposed into exponent `k` and normalized mantissa interval `z`, then evaluated as `log2(z/c) + log2(c) + k`.

## Dependencies
The file depends on `fdlibm.h`, `<math.h>`, `<stdint.h>`, `math_config.h`, `__log2_data` from `log2_data.c`, and shared double error helpers.

## Integration Points
`log2` is part of the common double source list. It is parallel to `log.c` but uses base-2 constants and a different table size.

## Risks
The non-FMA path requires `tab2` high/low center values to be present. Accuracy depends on polynomial and table macros in `math_config.h`. The special function declaration syntax may surprise tools that scan only simple `log2` definitions.

## Test/Build Signals
Tests should cover powers of two, values near 1, subnormals, zero, negatives, infinities, NaNs, and ULP checks under FMA and non-FMA builds. Build signals include successful link with `log2_data.c`.
