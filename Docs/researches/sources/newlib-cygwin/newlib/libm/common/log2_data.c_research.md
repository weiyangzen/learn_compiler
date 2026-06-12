# Research: sources/newlib-cygwin/newlib/libm/common/log2_data.c

## Purpose
`log2_data.c` defines the constant tables and polynomial coefficients used by the double-precision `log2` implementation.

## Important APIs/Data Structures
The exported hidden object is `const struct log2_data __log2_data`. It contains split inverse-ln2 constants, near-1 and general polynomial coefficients, `tab` entries with inverse centers and `log2(c)`, and optional `tab2` center splits when `!HAVE_FAST_FMA`.

## Control Flow
There is no runtime control flow. Preprocessor conditionals select data for `LOG2_TABLE_BITS`, `LOG2_POLY_ORDER`, `LOG2_POLY1_ORDER`, and `HAVE_FAST_FMA`.

## Dependencies
The file depends on `fdlibm.h`, `math_config.h`, and the exact `struct log2_data` layout declared in `math_config.h`.

## Integration Points
`log2.c` reads this object through macros. Non-FMA builds require the extra `tab2` data for split-center arithmetic.

## Risks
Constants are precision-critical and must match the algorithm's interval partitioning. Changing table bit counts without regenerating data can break accuracy or indexing. Conditional data must match the configured FMA path.

## Test/Build Signals
Build signals include successful definition of `__log2_data` with no layout mismatch. Runtime signals are `log2` ULP tests that sweep all table intervals and compare FMA versus non-FMA configurations.
