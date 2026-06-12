# Research: sources/newlib-cygwin/newlib/libm/test/gamma_vec.c

## Purpose
Provides the double-precision vector table and test entry point for `gamma`. The table covers finite inputs from negative non-integers through near zero and positive values, recording expected gamma-function results as hexadecimal words.

## Important APIs/Data Structures
The primary data structure is `one_line_type gamma_vec[]`, with 284 brace rows including the terminating `0,};` sentinel. Each row stores a leading tolerance/status field, metadata, `__LINE__`, two expected-result words, and one input encoded as two words. The file exposes `test_gamma(m)`, which calls `run_vector_1(m, gamma_vec, (char *)(gamma), "gamma", "dd")`.

## Control Flow
The file has no computation beyond the test entry point. The harness calls `test_gamma`; `test_gamma` delegates to `run_vector_1`; the runner walks `gamma_vec` until the sentinel, calls `gamma` on each decoded double input, and compares against the encoded result. Comments indicate negative non-integer values with sign changes near poles, a near-zero input with tiny expected result in this table's convention, and positive values growing to about `69.569` at input `29.5`.

## Dependencies
The file includes `test.h` for the vector type and runner and depends on the math function symbol `gamma`. The `"dd"` signature string indicates a double result from a single double argument.

## Integration Points
`test_gamma` is the libm test-driver hook. The data table integrates with the same one-argument double path as `fabs_vec.c` and `floor_vec.c`, but its expected values stress a more numerically complex function with rapidly changing regions near negative integers.

## Risks
Gamma-function conventions can vary between libraries and historical APIs, so the tested `gamma` symbol must match the expectations used to generate this table. Values near poles and sign changes are numerically sensitive, and the leading tolerance/status field varies across rows. The table is finite-input focused and does not visibly include NaN, infinity, or exact pole cases.

## Test/Build Signals
Build should succeed when `test.h`, `run_vector_1`, and `gamma` are available. Runtime success means the harness accepts all encoded expected values across negative non-integer samples, near-zero behavior, moderate positive inputs, and the larger positive tail.
