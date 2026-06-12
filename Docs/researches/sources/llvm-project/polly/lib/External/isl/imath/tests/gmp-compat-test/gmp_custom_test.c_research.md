# Research: sources/llvm-project/polly/lib/External/isl/imath/tests/gmp-compat-test/gmp_custom_test.c

## Purpose
`gmp_custom_test.c` supplies custom GMP-side C wrappers for operations that the generated `ctypes` harness cannot compare with a simple output string. It focuses on `mpz_export` and `mpz_import`, where raw buffers and pointer-return behavior matter.

## Important APIs/Data Structures
The file defines `test_mpz_export()` and `test_mpz_import()`. Both allocate GMP integer objects with `mpz_t`, initialize them with `mpz_init`, parse decimal input with `mpz_set_str`, and use GMP import/export APIs. `test_mpz_import()` formats a result string with `sprintf` and `mpz_get_str`.

## Control Flow
`test_mpz_export()` parses the input integer and directly stores the result of `mpz_export()` in `*out`, leaving byte comparison to the Python harness. `test_mpz_import()` exports a source integer, imports it into a second integer, compares absolute values with `mpz_cmpabs`, then writes the comparison result and reconstructed integer text into `out`.

## Dependencies
The file depends on GMP declarations for `mpz_t`, `mpz_init`, `mpz_set_str`, `mpz_export`, `mpz_import`, `mpz_cmpabs`, and `mpz_get_str`, plus C formatting through `sprintf`.

## Integration Points
It is compiled into the GMP reference shared object loaded as `gmp_test.so` by `runtest.py`. Its function names match the custom wrappers emitted by `genpytest.py`.

## Risks
The functions do not clear initialized GMP integers or free buffers returned by `mpz_export(NULL, ...)`, which is acceptable for short test processes but risky for long-running harness reuse. The output buffer size is controlled by the Python caller, so oversized results could overflow if the harness passes too small a buffer.

## Test/Build Signals
Successful build requires GMP headers and library linkage. Runtime success is indicated when Python custom tests report byte-for-byte parity with `imath_custom_test.c`.
