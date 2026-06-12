# Research: sources/newlib-cygwin/newlib/libm/test/sqrtf_vec.c

## Purpose

`sqrtf_vec.c` provides the single-precision Newlib libm vector table for `sqrtf`. It records expected result bit patterns for 284 unary floating-point test cases and exposes `test_sqrtf` as the harness entry point for running those cases.

The table covers negative-domain inputs, zero, dense fractional positive values, pi-related constants, and wider positive inputs up to about `29.5`. It is the float-signature companion to the double `sqrt` vector pattern, but expected values are encoded through the shared double-word `one_line_type` representation.

## Important APIs and Data Structures

- `#include "test.h"` supplies `one_line_type` and the shared vector-runner declarations.
- `one_line_type sqrtf_vec[]` is the exported vector table.
- Each row carries harness metadata, `__LINE__`, two words for the expected result, and two words for the input.
- The table has 284 data rows and ends with the sentinel `0,};`.
- `test_sqrtf(m)` calls `run_vector_1(m, sqrtf_vec, (char *)(sqrtf), "sqrtf", "ff")`.
- The `"ff"` signature tells the generic runner to treat the function as float-returning with one float input.

## Control Flow

The file has no local loop or comparison logic. The wrapper delegates all execution to `run_vector_1`, which walks `sqrtf_vec` until the sentinel, decodes input bits, calls `sqrtf`, and compares the result against the expected bits using the per-row metadata.

Negative rows use the error metadata field value `13` and an expected encoded value shown in comments as `64.0000`, while ordinary successful rows use error metadata `0`. The comments provide decimal `expected=f(input)` intent, but the hex words are the authoritative test values.

## Dependencies

- `test.h` for the `one_line_type` record contract and `run_vector_1`.
- The libm symbol `sqrtf`.
- Harness support for the `"ff"` signature and IEEE-like word decoding.

Only this listed source file and the shared listed harness headers/sources were researched.

## Integration Points

`test_sqrtf` is the integration hook consumed by the broader libm test driver. The function name string `"sqrtf"` is used for diagnostics, and each row's `__LINE__` supports source-line failure reporting through the harness.

The vector depends on the same generated-table convention used by neighboring libm vector files: a global table, a sentinel, and a one-line wrapper around `run_vector_1`.

## Risks

- Negative-domain behavior is encoded via harness metadata rather than an obvious source-level NaN, so runner interpretation matters.
- The function pointer cast to `char *` and the old-style `test_sqrtf(m)` declaration are legacy C idioms that may trigger strict compiler diagnostics.
- Bit-exact expectations can be sensitive to target float rounding, word ordering, and libm exception policy.
- A bad `"ff"` signature would make the runner decode the table incorrectly.

## Test and Build Signals

Build success requires `sqrtf`, `one_line_type`, and `run_vector_1` to resolve. Runtime success is `test_sqrtf` completing all 284 rows without mismatch reports. Useful failures should include the active function name `sqrtf` and the embedded vector `__LINE__`.
