# Research: sources/newlib-cygwin/newlib/libm/test/floor_vec.c

## Purpose
Provides the double-precision floor vector table and test entry point for `floor`. The table checks downward rounding for negative fractions, near-zero values, positive fractions, and larger positive finite inputs.

## Important APIs/Data Structures
The file defines `one_line_type floor_vec[]`, with 284 brace rows including the `0,};` sentinel. Each data row stores metadata, source `__LINE__`, expected-result words, and one double input encoded as two hexadecimal words. The entry point `test_floor(m)` calls `run_vector_1(m, floor_vec, (char *)(floor), "floor", "dd")`.

## Control Flow
There is no local loop or conditional code. `test_floor` delegates to the vector runner, which is expected to iterate until the sentinel and call `floor` for each encoded input. The comments show key expected behavior: values from about `-1.20` to `-1.01` floor to `-2`, negative values between `-1` and `0` floor to `-1`, tiny positive input remains `0`, and positive fractional inputs truncate downward to the next lower integer.

## Dependencies
The file includes `test.h` for the vector type and runner. It depends on the math library symbol `floor`. The `"dd"` signature string records a double result from one double argument.

## Integration Points
`test_floor` is the integration hook used by the libm test harness. The table format matches the one-argument double vector convention used by adjacent files, so it can be consumed by the same `run_vector_1` implementation.

## Risks
Floor is especially sensitive around integral boundaries and signed zero, but this table mainly covers finite decimal-step samples. The expected words must preserve negative-direction rounding; replacing floor expectations with truncation expectations would break negative cases. Old-style `test_floor(m)` syntax may produce warnings under stricter prototypes.

## Test/Build Signals
Build should pass with `test.h` and `floor` linked. Runtime success means all finite samples produce the encoded integer-valued double results, especially `-1.x -> -2`, `-0.x -> -1`, `0.x -> 0`, and larger positive values such as `22.7 -> 22` and `29.5 -> 29`.
