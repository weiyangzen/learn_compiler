# Research: sources/newlib-cygwin/newlib/libm/test/y0f_vec.c

## Purpose

`y0f_vec.c` supplies the single-precision vector tests for the Bessel function `y0f`. It defines a 284-row `one_line_type` table and a `test_y0f` wrapper for the common Newlib libm vector runner.

The coverage mirrors `y0_vec.c` but uses the float signature. It includes negative-domain cases, positive fractional inputs, constants, and wider positive inputs where `y0f` oscillates.

## Important APIs and Data Structures

- `#include "test.h"` supplies the vector type and runner declarations.
- `one_line_type y0f_vec[]` is the exported test table.
- The table has 284 data rows; 143 rows use error metadata `13` and 141 rows use `0`.
- Each row embeds `__LINE__`, expected-result words, and input words.
- The final sentinel is `0,};`.
- `test_y0f(m)` calls `run_vector_1(m, y0f_vec, (char *)(y0f), "y0f", "ff")`.

## Control Flow

There is no local iteration. `test_y0f` passes the table and `y0f` function pointer to `run_vector_1`, which decodes float inputs, calls the function, and compares actual output and error behavior against each row.

Initial negative rows encode domain-error expectations with a `64.0000` placeholder result in comments. Ordinary rows use expected Bessel values for positive-domain inputs.

## Dependencies

- `test.h` and `run_vector_1`.
- The libm symbol `y0f`.
- Harness support for the `"ff"` signature and for interpreting row error metadata.

Only the listed source files were inspected.

## Integration Points

`test_y0f` is the suite hook for float Bessel `y0` coverage. Diagnostics flow through the name string `"y0f"` and per-row `__LINE__`.

It integrates with the same generated vector infrastructure as `sqrtf_vec.c`, `tanf_vec.c`, and `tanhf_vec.c`.

## Risks

- Nonpositive-domain handling for `y0f` depends on errno/math-error conventions encoded outside this file.
- Float Bessel implementations may differ in low-order bits, especially for oscillatory larger inputs.
- The legacy `char *` function-pointer cast and K&R-style wrapper can fail stricter builds.
- The table is data-heavy and manually editing one word can silently change a test case.

## Test and Build Signals

Build success requires `y0f` and the shared vector harness. Runtime success is a clean pass through all 284 `y0f_vec` rows. Failure output should tie back to `"y0f"` and the row's source line.
