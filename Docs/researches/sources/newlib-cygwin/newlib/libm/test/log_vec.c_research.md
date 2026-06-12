# Research: sources/newlib-cygwin/newlib/libm/test/log_vec.c

## Purpose

`log_vec.c` is a Newlib libm vector-test source for the double-precision natural logarithm `log`. It defines a precomputed `one_line_type` table and a wrapper that connects the table to the shared libm vector harness.

The table includes domain-error rows for negative inputs, small positive values with negative logarithm results, values around 1.0, and larger positive values. Expected outputs and inputs are encoded as high/low 32-bit words so the harness can perform binary-level comparisons with per-row tolerances.

## Important APIs/Data Structures

- `#include "test.h"` supplies the table type and vector runner.
- `one_line_type log_vec[]` stores one expected double result and one double input per row, plus metadata fields for allowed error, expected math error state, expected errno seed/value, and source-line diagnostics.
- Rows for invalid negative arguments visibly use an expected result word pattern corresponding to the file's sentinel-like `mretval` value in comments and metadata that marks domain error behavior.
- `0,};` terminates the vector array for the harness iterator.
- `test_log(m)` calls `run_vector_1(m, log_vec, (char *)(log), "log", "dd");`.

## Control Flow

The file itself only declares data and the wrapper. Runtime flow begins when `test_log(m)` is called. It delegates to `run_vector_1`, which walks `log_vec` until the terminating zero row, decodes each input as a double under the `"dd"` signature, invokes `log`, and compares the returned double with the encoded expected result.

For every row, the harness can reset `errno`, set line context from `__LINE__`, and report inaccuracies using the `"log"` label. Vector-regeneration mode can also use the same wrapper path to emit updated rows.

## Dependencies

- Local dependency: `test.h`.
- Harness dependency: `run_vector_1` and its support functions for converting word pairs and measuring magnitude of error.
- Math dependency: the `log` symbol under test.
- ABI/data dependency: each row assumes double values are reconstructed from `msw` and `lsw` fields in the order expected by the harness.

## Integration Points

- `test_log(m)` is the file's integration hook.
- `math.c` calls `test_log(0)` from `test_math()`, placing this vector in the aggregate libm test sequence.
- The `"dd"` signature tells `run_vector_1` to call a one-argument double function returning double.
- The row `__LINE__` field integrates with the harness's `line()` and failure printing paths.

## Risks

- Domain-error behavior for `log` is platform- and configuration-sensitive around `errno` and legacy `matherr`; parts of the harness's error checks are disabled in `math.c`, so numerical comparison is the primary active signal.
- The table mixes special invalid-domain rows with ordinary finite rows. Manual edits must preserve metadata as well as numeric words.
- The raw hexadecimal representation is hard to audit visually and vulnerable to copy/paste shifts.
- The old-style wrapper and function-pointer cast follow the existing harness but may be fragile with modern strict prototypes.
- Coverage visible here is finite scalar coverage; NaN, infinity, signed zero, and subnormal edge behavior may require other files.

## Test/Build Signals

- The source has 288 lines, starts `log_vec[]` at line 2, terminates the table at line 287, and defines `test_log(m)` at line 288.
- `test_math()` in `math.c` calls `test_log(0)`.
- A failing row should be reported by the shared harness under the `"log"` function name with the vector row's embedded line number.
