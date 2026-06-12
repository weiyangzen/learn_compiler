# Research: sources/newlib-cygwin/newlib/libm/test/exp_vec.c

## Purpose

`exp_vec.c` provides double-precision exponential-function fixtures for newlib libm testing. It checks `exp` over negative inputs, near-zero and moderate values, and larger positive inputs that produce large finite results.

## Important APIs/Data Structures

- `one_line_type exp_vec[]` stores tolerance/metadata, `__LINE__`, expected result words, and input words.
- The table covers a smooth increasing range from values near `exp(-1.2)` through large finite outputs for inputs near `29.5`.
- `test_exp(m)` calls `run_vector_1(m, exp_vec, (char *)(exp), "exp", "dd")`.
- The `"dd"` signature marks `exp` as double-returning with a double argument.

## Control Flow

The file does not implement the exponential algorithm. The test harness calls `test_exp`, which delegates to `run_vector_1`. The runner walks `exp_vec` until `0,`, reconstructs each double argument, invokes `exp`, and checks the actual result against the expected encoded double and tolerance.

## Dependencies

The file depends on `test.h` for the table type and runner. It depends on the libm `exp` symbol. The expected data assumes the runner's word-pair decoding matches the generated fixture format.

## Integration Points

`test_exp` is the integration hook for the broader libm test executable. The vector data exercises the core exponential path and can catch regressions in argument reduction, polynomial approximation, scaling, and rounding in the linked `exp` implementation.

## Risks

Positive high-end rows are sensitive to scaling and rounding while still below overflow. Negative rows require accurate subunit results. The table's generated bit patterns should not be hand-edited casually. The legacy function-pointer cast and old-style wrapper are harness-specific and may warn or fail under stricter compilation settings.

## Test/Build Signals

Build signals include successful compilation and linkage to `exp` and `run_vector_1`. Runtime signals include passing the dense negative-to-small-positive region, passing large finite cases near the end of the table, and reporting mismatches with embedded line numbers.
