# Research: sources/newlib-cygwin/newlib/libm/test/j1_vec.c

## Purpose

`j1_vec.c` is a Newlib libm vector-test source for the double-precision Bessel function `j1`. It stores expected results for a broad set of double inputs and exposes a small wrapper so the shared vector harness can validate the library's `j1` implementation.

The table includes a dense sweep around roughly `-1.2` through positive values, constants such as `pi/2`, `pi`, and `3*pi/2`, and wider samples from about `-30.0` to `29.5`. Because `j1` is sign-sensitive for negative inputs, the table includes both negative and positive argument regions with expected signs encoded in the result words.

## Important APIs/Data Structures

- `#include "test.h"` is the sole visible include and provides the test harness interfaces used here.
- `one_line_type j1_vec[]` is the vector table. Each row stores metadata, `__LINE__`, expected double result words, and one double input argument.
- Rows after `__LINE__` carry four 32-bit hex words: two for the expected result and two for the argument.
- The first metadata field varies, including values such as `52`, `57`, `58`, `59`, `60`, `61`, `62`, `63`, and `64`; the remaining visible metadata fields are `0,123`.
- The table ends with the `0,};` sentinel.
- `test_j1(m)` calls `run_vector_1(m,j1_vec,(char *)(j1),"j1","dd");`.

## Control Flow

The file itself contains only data plus the wrapper. When invoked, `test_j1(m)` hands the table and the `j1` function pointer to `run_vector_1`. The harness then iterates until the sentinel, decodes each row using the `"dd"` descriptor, calls `j1` with one double argument, and compares the double result with the encoded expected result.

Failure reporting can use each row's `__LINE__` value to identify the vector entry that failed.

## Dependencies

- `test.h`, visible from the include.
- `run_vector_1`, visible from the wrapper call.
- The `j1` math symbol under test.
- The shared `one_line_type` row encoding used by the libm vector tests.

This source does not include math headers directly; its visible dependency boundary is the local test harness include and the wrapper's target symbol.

## Integration Points

- `j1_vec` is the table consumed by the harness.
- `test_j1(m)` is the file's exported test entry point.
- `"j1"` is the harness-visible test name.
- `"dd"` links this table to a double-return, single-double-argument call shape.

## Risks

- Any manual edit to the hex data can silently change the tested input or expected output.
- The table relies on exact interpretation of the two-word double encoding.
- The rounded comments can be misleading for precision work and should not be treated as authoritative.
- The descriptor `"dd"` must stay synchronized with the target function and row layout.
- The sentinel controls table termination; damaging it would create an out-of-bounds harness walk.
- The old-style function definition and function-pointer cast reflect legacy harness conventions and may be sensitive to compiler strictness.

## Test/Build Signals

- The file has 285 lines.
- `j1_vec` starts at line 2 and the sentinel is on line 284.
- There are 280 brace-started vector rows before the sentinel.
- The direct runtime signal is `test_j1(m)` on line 285 calling `run_vector_1` with `"j1"` and `"dd"`.
