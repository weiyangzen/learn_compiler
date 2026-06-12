# Research: sources/newlib-cygwin/newlib/libm/test/tanf_vec.c

## Purpose

`tanf_vec.c` is the single-precision vector table for testing Newlib's `tanf` implementation. It contains 284 unary math cases and exposes `test_tanf` for the shared vector harness.

The test shape mirrors the double `tan` vector while using the float signature. It covers dense samples near `-1.2` through positive values, selected pi-related constants, and wider inputs up to about `29.5`.

## Important APIs and Data Structures

- `#include "test.h"` supplies the common vector types and runner interface.
- `one_line_type tanf_vec[]` is the table of expected results and inputs.
- All rows use error metadata `0`; precision/tolerance metadata varies by row.
- `0,};` terminates the vector data.
- `test_tanf(m)` delegates to `run_vector_1(m, tanf_vec, (char *)(tanf), "tanf", "ff")`.
- The `"ff"` signature tells the runner that both argument and result are float-level values.

## Control Flow

The wrapper hands the table to `run_vector_1`; the file itself performs no iteration. The runner decodes each row, calls `tanf`, compares the result, and uses the function-name and `__LINE__` metadata for reporting.

The comments provide decimal approximations for readability, but correctness is judged by the encoded words and row metadata.

## Dependencies

- `test.h` for `one_line_type` and `run_vector_1`.
- The libm symbol `tanf`.
- Harness support for float decoding and comparison under the `"ff"` signature.

No broader project research was performed.

## Integration Points

`test_tanf` is the libm-suite hook for this vector. It shares table format and runner behavior with `tan_vec.c`, allowing the same harness to compare double and float implementations by changing only the function pointer and signature string.

## Risks

- `tanf` results are heavily influenced by argument reduction and float rounding, especially for larger inputs.
- Some expected values have loose or unusual tolerance metadata, so failures need row-level interpretation.
- Legacy function-pointer casting and old-style wrapper syntax can conflict with strict compilers.
- A mismatch between `"ff"` and the table's encoded values would produce misleading failures.

## Test and Build Signals

Successful build requires `tanf` and the vector harness symbols. Successful runtime is a clean `test_tanf` pass over all 284 entries, with diagnostics attributed to `"tanf"` and each row's `__LINE__` on failure.
