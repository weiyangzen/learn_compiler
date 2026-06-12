# Research: sources/newlib-cygwin/newlib/libm/test/fabs_vec.c

## Purpose
Provides the double-precision absolute-value vector table and test entry point for `fabs`. The data verifies that negative inputs become positive, positive inputs are preserved, and tiny near-zero values remain magnitude-correct.

## Important APIs/Data Structures
The main data structure is `one_line_type fabs_vec[]`, sourced from `test.h`. Each vector row carries metadata, `__LINE__`, two expected-result words, and two input words. The table has 284 brace rows including the terminal `0,};` sentinel. The local test entry point is `test_fabs(m)`, which calls `run_vector_1(m, fabs_vec, (char *)(fabs), "fabs", "dd")`.

## Control Flow
The file itself performs no branching. The surrounding harness calls `test_fabs`, and `test_fabs` immediately delegates to `run_vector_1`. The runner is expected to walk `fabs_vec` until the zero sentinel, decode each double input, call `fabs`, and compare the double result against the encoded expected value.

## Dependencies
The file includes `test.h` for the vector type and runner declaration. It depends on the C math symbol `fabs`. The `"dd"` signature string indicates a double result and one double argument.

## Integration Points
`test_fabs` connects this vector table to the common libm vector-test harness. The rows are compatible with other one-argument double vector files in this directory: result words first, input words second, followed by a sentinel that terminates iteration.

## Risks
The vector format relies on exact ordering of hexadecimal words; any swapped expected/input pair would invert the test meaning. The file uses old-style untyped function syntax for `test_fabs(m)`, so stricter compiler modes may warn even if the existing harness accepts it. Since absolute value is simple, the main coverage risk is special cases absent from this table, such as infinities, NaNs, and signed zero semantics.

## Test/Build Signals
Build signals are successful compilation with `test.h` and linkage against `fabs`. Runtime success means all negative samples from roughly `-1.2` through small magnitudes become positive, positive samples remain unchanged through about `29.5`, and the sentinel stops the runner cleanly.
