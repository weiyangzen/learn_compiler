# Research: sources/newlib-cygwin/newlib/libm/test/tan_vec.c

## Purpose

`tan_vec.c` defines the double-precision vector test data for the libm `tan` function. It provides 284 bit-pattern cases and a `test_tan` wrapper that binds those cases to the shared unary math-vector runner.

The data covers negative and positive values around zero and one, pi-related inputs, and a wider range from roughly `-30.0` to `29.5`, including values where tangent changes rapidly.

## Important APIs and Data Structures

- `#include "test.h"` supplies `one_line_type` and the runner interface.
- `one_line_type tan_vec[]` stores per-row tolerance metadata, source line, expected-result words, and input words.
- All 284 rows use error metadata `0`, indicating ordinary comparison cases rather than domain-error rows.
- The `0,};` sentinel terminates the table.
- `test_tan(m)` calls `run_vector_1(m, tan_vec, (char *)(tan), "tan", "dd")`.
- The `"dd"` signature identifies a double-returning unary function taking a double argument.

## Control Flow

There is no local algorithm beyond the wrapper. `run_vector_1` is responsible for iterating through `tan_vec`, decoding each double input, invoking `tan`, and comparing the actual result against the encoded expected result according to the row metadata.

Rows are documented with comments of the form `expected=f(input)`, while the expected and input hex words are the source of truth used by the harness.

## Dependencies

- `test.h` for the vector data contract.
- The libm symbol `tan`.
- The shared vector runner's support for `"dd"` and double word decoding.

Only the listed source files were used for this report.

## Integration Points

`test_tan` is the file's integration point into the libm test suite. The function-name string `"tan"` and `__LINE__` values provide diagnostics when a row fails.

The file follows the same generated vector-file convention as neighboring `*_vec.c` tests, so any change in `one_line_type` or `run_vector_1` affects it directly.

## Risks

- Tangent is sensitive near argument-reduction boundaries and asymptotes; bit-level expectations may differ across libm implementations or precision modes.
- The function pointer cast through `char *` is non-portable under strict modern C rules.
- Old-style `test_tan(m)` lacks an explicit parameter type in this file.
- The table relies on consistent endianness and IEEE-style double-word interpretation by the harness.

## Test and Build Signals

Build success requires `tan`, `one_line_type`, and `run_vector_1`. Runtime success is `test_tan` completing all 284 rows without vector mismatch output. Failures should identify `"tan"` and the row's `__LINE__`.
