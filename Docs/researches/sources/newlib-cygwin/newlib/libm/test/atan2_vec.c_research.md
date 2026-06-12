# Research: sources/newlib-cygwin/newlib/libm/test/atan2_vec.c

## Purpose

`atan2_vec.c` is a Newlib libm vector-test data source for the double-precision `atan2` function. It defines a large `one_line_type atan2_vec[]` table of expected outputs and two-input argument pairs, then exposes `test_atan2(m)` to run that table through the shared vector-test harness.

The file is not an implementation of `atan2`; it is regression data plus a small harness adapter. Its cases exercise quadrant-sensitive `atan2(y, x)` behavior over a dense grid of positive and negative double values, encoded as high/low 32-bit hexadecimal words so the test can compare exact binary floating-point expectations.

## Important APIs/Data Structures

- `#include "test.h"` supplies the `one_line_type` structure and the `run_vector_1` test helper used by this vector file.
- `one_line_type atan2_vec[]` is the central data structure. Each non-terminating entry has the shape used throughout the libm vector tests: metadata fields, `__LINE__`, expected result words, and argument words.
- The leading numeric metadata in each row is consistently `62,0,123,__LINE__`. In this harness family these fields are consumed by the common vector runner as per-case tolerances/status metadata and source-line diagnostics.
- The expected return value and both `atan2` inputs are represented as pairs of 32-bit words. For this file, each row carries one double result and two double arguments, matching the `"ddd"` signature string in the wrapper.
- The table terminates with `0,};`, which is the sentinel expected by the vector runner when walking the array.
- `test_atan2(m)` is the only callable test wrapper in this file. It calls `run_vector_1(m, atan2_vec, (char *)(atan2), "atan2", "ddd");`.

## Control Flow

There is no branching or executable control flow inside the vector table itself. At test runtime, the flow is:

1. The broader libm test program calls `test_atan2(m)`.
2. `test_atan2` passes the mode argument `m`, the `atan2_vec` table, the `atan2` function pointer cast to `char *`, the display name `"atan2"`, and the signature descriptor `"ddd"` to `run_vector_1`.
3. `run_vector_1` iterates the table until the sentinel row, decodes each row according to the `"ddd"` descriptor, calls `atan2` with two double arguments, and compares the returned double with the encoded expected result using the metadata/tolerance fields.
4. Any mismatch can be reported against the embedded `__LINE__` value, making failures traceable to the exact vector row.

## Dependencies

- Local header dependency: `test.h`, which defines the vector row type and shared test declarations/macros.
- Harness dependency: `run_vector_1`, provided by the libm test infrastructure.
- Math dependency: the standard/Newlib `atan2` symbol under test.
- Build-system dependency: the file is listed in `newlib/libm/test/Makefile.inc`, so it is compiled as part of the libm test source set.

The file does not include `<math.h>` directly; the visible dependency boundary is intentionally kept at `test.h`, which centralizes the test harness and math declarations for these generated vector sources.

## Integration Points

- The exported test entry point is `test_atan2(m)`.
- The shared math test driver integrates function-specific vector wrappers by name; this file follows the same convention as other `*_vec.c` files.
- The `"atan2"` label is used by the harness for reporting.
- The `"ddd"` signature is the contract between this vector file and `run_vector_1`: one double return value, two double inputs.
- `Makefile.inc` includes `atan2_vec.c`, making the file part of the libm test compilation list.

## Risks

- The vector rows are dense numeric data with no inline semantic labels. A single changed hex word can silently alter an expected result or an input while still compiling.
- Because values are encoded as raw words, the table depends on the harness interpreting word order and floating-point width exactly as intended.
- The sentinel `0,` is required for iteration termination; removing or corrupting it would let the runner read beyond the table.
- The wrapper uses old-style K&R function syntax and casts the `atan2` function pointer to `char *`, matching the legacy harness style but carrying portability risk on stricter compilers.
- The `"ddd"` descriptor must stay synchronized with both the table layout and the target function. A descriptor mismatch would cause invalid argument decoding or misleading failures.
- `atan2` is quadrant- and signed-zero-sensitive. This table covers broad finite positive/negative grids, but special IEEE cases such as infinities, NaNs, and signed zeros may be covered elsewhere rather than in this file.

## Test/Build Signals

- The source has 1604 lines: line 1 includes `test.h`, line 2 starts `atan2_vec[]`, and line 1604 defines `test_atan2(m)`.
- The file is referenced by `sources/newlib-cygwin/newlib/libm/test/Makefile.inc`, indicating it participates in the libm test build.
- The direct runtime signal is the shared vector harness result for `atan2`; failures should be reported using the `"atan2"` test name and the `__LINE__` values stored in each vector row.
- A useful local validation for edits is compiling the libm test target that includes `atan2_vec.c` and running the math vector tests that call `test_atan2(0)`.
