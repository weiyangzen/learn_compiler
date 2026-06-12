# Research: sources/newlib-cygwin/newlib/libm/test/floorf_vec.c

## Purpose
Provides the single-precision floor vector table and test entry point for `floorf`. It verifies float-result downward rounding across negative, near-zero, positive fractional, and larger finite inputs.

## Important APIs/Data Structures
The table `one_line_type floorf_vec[]` contains 284 brace rows including the terminating `0,};` row. Each row stores a leading tolerance/status field, metadata, `__LINE__`, expected-result words, and one encoded input. The test entry point is `test_floorf(m)`, which calls `run_vector_1(m, floorf_vec, (char *)(floorf), "floorf", "ff")`.

## Control Flow
Execution enters through `test_floorf`, then immediately transfers to `run_vector_1`. The runner walks `floorf_vec` until the sentinel, decodes each float input according to the `"ff"` signature, calls `floorf`, and compares the encoded expected result. The vector comments demonstrate the intended cases: negative fractions floor away from zero, positive fractions floor toward the lower integer, and exact or near-exact integers stay stable.

## Dependencies
The file depends on `test.h` for `one_line_type` and `run_vector_1`. It also depends on the math function `floorf`. No helper functions or additional headers are defined locally.

## Integration Points
`test_floorf` integrates this data set with the common libm vector-test driver. Compared with `floor_vec.c`, the `"ff"` signature and float-rounded expected words route execution through the single-precision test path.

## Risks
The leading row field varies substantially, especially between negative and positive regions, so regenerating or editing the table must preserve those values. Float rounding can make comments differ slightly from exact decimal expectations. Coverage risk remains around special values, signed zero, subnormals, and exact integer boundaries not represented by the generated sweep.

## Test/Build Signals
Build should succeed when `test.h`, `run_vector_1`, and `floorf` are available. Runtime success means the harness reports matching float results for negative fractional floors, near-zero handling, positive fractional floors, and larger inputs up to about `29.5`.
