# Research: sources/newlib-cygwin/newlib/libm/common/log_data.c

## Purpose
`log_data.c` defines the constants used by the non-obsolete double-precision natural logarithm implementation.

## Important APIs/Data Structures
The exported hidden object is `const struct log_data __log_data`. It contains split `ln2`, near-1 polynomial coefficients, general polynomial coefficients, interval table entries with inverse centers and `log(c)`, and optional split center values for non-FMA arithmetic.

## Control Flow
The file has no runtime branches. Compile-time conditionals select coefficient blocks and optional tables based on `LOG_TABLE_BITS`, `LOG_POLY_ORDER`, `LOG_POLY1_ORDER`, and `HAVE_FAST_FMA`.

## Dependencies
Dependencies are `fdlibm.h`, `math_config.h`, and the `struct log_data` declaration. It is built only for non-obsolete math.

## Integration Points
`log.c` consumes this object through macros. Its table layout mirrors the algorithm's interval decomposition and must stay synchronized with `math_config.h`.

## Risks
Precision and table-index correctness are the main risks. Non-FMA configurations need `tab2`; omitting or mismatching it can produce significant accuracy regressions. Constant edits are hard to review without regeneration and ULP testing.

## Test/Build Signals
Build signals include successful hidden symbol definition and link with `log.c`. Runtime signals are logarithm accuracy tests around table boundaries, near 1.0, subnormal normalization, and non-FMA builds.
