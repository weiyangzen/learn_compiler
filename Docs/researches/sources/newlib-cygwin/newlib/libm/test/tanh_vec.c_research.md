# Research: sources/newlib-cygwin/newlib/libm/test/tanh_vec.c

## Purpose

`tanh_vec.c` defines double-precision vector tests for the hyperbolic tangent function `tanh`. The file supplies a 284-row `one_line_type` table plus a wrapper, `test_tanh`, for executing the table through the shared math-vector runner.

The cases cover negative and positive fractional inputs, zero, selected constants, and large positive values where `tanh` saturates to `1.00000` in the expected comments.

## Important APIs and Data Structures

- `#include "test.h"` supplies the vector record type and runner declarations.
- `one_line_type tanh_vec[]` stores expected output words and input words with per-row metadata.
- All rows use error metadata `0`.
- The final `0,};` sentinel marks the end of the array.
- `test_tanh(m)` calls `run_vector_1(m, tanh_vec, (char *)(tanh), "tanh", "dd")`.
- The `"dd"` signature identifies the function as double-to-double.

## Control Flow

`test_tanh` delegates the entire run to `run_vector_1`. The runner iterates over `tanh_vec`, calls `tanh` for each decoded input, and compares the actual and expected double bit patterns according to the row metadata.

The table's later large positive rows intentionally check saturation behavior: inputs around `21.0` through `29.5` all expect exactly encoded `1.0`.

## Dependencies

- `test.h` and the shared vector runner.
- The libm symbol `tanh`.
- IEEE-style double word interpretation in the harness.

Only listed files were inspected.

## Integration Points

`test_tanh` is the suite-facing entry point. It integrates with the generic vector framework via the global table, the function pointer, the name `"tanh"`, and the `"dd"` signature.

This file pairs naturally with `tanhf_vec.c`, which tests the float variant with the same broad input coverage.

## Risks

- Exact saturation expectations for large inputs may expose implementation differences in cutoff thresholds.
- Bit-level comparisons are sensitive to target floating-point mode and libm algorithm details.
- The function pointer cast to `char *` and K&R-style wrapper syntax are legacy portability risks.
- The table's readability comments are approximate; edits must preserve the hex words as authoritative data.

## Test and Build Signals

Build success requires `tanh` and the vector harness. Runtime success is all 284 `tanh_vec` rows passing under `test_tanh`; failures should report the `"tanh"` name and row line.
