# Research: sources/newlib-cygwin/newlib/libm/test/fmod_vec.c

## Purpose
Provides the double-precision remainder vector table and test entry point for `fmod`. The table exercises two-argument finite cases where the dividend is generally smaller in magnitude than the divisor, so the expected result often equals the dividend.

## Important APIs/Data Structures
The main data structure is `one_line_type fmod_vec[]`, containing 284 brace rows including the `0,};` sentinel. Each non-sentinel row stores metadata, `__LINE__`, expected-result words, first-argument words, and second-argument words. The test entry point `test_fmod(m)` delegates to `run_vector_1(m, fmod_vec, (char *)(fmod), "fmod", "ddd")`.

## Control Flow
The file has a single runtime path. The harness calls `test_fmod`; `test_fmod` passes the vector table and `fmod` function pointer to `run_vector_1`; the runner iterates until the sentinel and calls `fmod` with two decoded double arguments. Comments show cases such as `fmod(-1.2, 2.8) = -1.2` and later positive dividends with larger positive divisors.

## Dependencies
The file includes `test.h` for vector infrastructure and depends on the math function `fmod`. The `"ddd"` signature string records a double result and two double arguments.

## Integration Points
`test_fmod` is the harness integration point for two-argument double testing. Its row layout extends the one-argument format by appending the second operand after the dividend, which makes the table dependent on the runner's `"ddd"` decoding path.

## Risks
Two-argument rows are more fragile than one-argument rows because expected, dividend, and divisor word pairs can be confused. This table does not appear to target divide-by-zero, NaN, infinity, or same-magnitude boundary cases, so it is primarily a finite ordinary-input regression set. `fmod` sign rules depend on the dividend sign, making negative rows important.

## Test/Build Signals
Build should pass when `test.h`, `run_vector_1`, and `fmod` are available. Runtime success means the runner consumes all finite two-argument rows and verifies sign-preserving remainders for negative dividends, near-zero dividends, positive dividends, and larger positive samples.
