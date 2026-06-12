# Research: sources/llvm-project/polly/lib/External/isl/imath/tests/gmp-compat-test/imath_custom_test.c

## Purpose
`imath_custom_test.c` supplies the imath-side equivalents of the custom GMP tests for import/export behavior. It lets the compatibility harness compare imath's GMP-compatible API surface against the real GMP implementation.

## Important APIs/Data Structures
The file defines `test_mpz_export()` and `test_mpz_import()` using `impz_t` integer objects. It calls `impz_init`, `impz_set_str`, `impz_export`, `impz_import`, `impz_cmpabs`, and `impz_get_str`.

## Control Flow
`test_mpz_export()` parses a decimal integer string into an imath integer and returns the exported byte buffer through `*out`. `test_mpz_import()` exports an integer into raw bytes, imports those bytes into another integer, compares absolute values, and writes a formatted comparison/result string to the caller-provided buffer.

## Dependencies
The file depends on the imath GMP-compatibility declarations for the `impz_*` API and on C formatting through `sprintf`.

## Integration Points
It is compiled into `imath_test.so`, the imath implementation loaded by `runtest.py`. Function signatures intentionally mirror `gmp_custom_test.c`, so the generated Python custom wrappers can call both shared objects with the same argument layout.

## Risks
Like the GMP-side file, initialized integers and returned export buffers are not explicitly released. That is tolerable for isolated test runs but would matter in leak-sensitive execution. Correctness also depends on imath matching GMP's byte order, endian, nail-bit, and count semantics exactly.

## Test/Build Signals
Successful compilation requires imath compatibility headers and implementation objects. Runtime pass/fail signal comes from the generated Python custom tests comparing returned bytes and formatted import results against GMP.
