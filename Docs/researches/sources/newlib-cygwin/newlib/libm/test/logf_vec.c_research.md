# Research: sources/newlib-cygwin/newlib/libm/test/logf_vec.c

## Purpose

`logf_vec.c` is the single-precision companion to the natural-log vector tests. It provides expected results for `logf` in a `one_line_type` table and exposes a wrapper for the common libm vector harness.

The file checks float-return behavior for negative-domain inputs and a range of positive finite arguments. Although values are stored as two 32-bit words in each row, the wrapper's `"ff"` signature causes the harness to call the float function path.

## Important APIs/Data Structures

- `#include "test.h"` brings in the shared vector-test types and runner.
- `one_line_type logf_vec[]` is the data table. Each row carries metadata, the row's `__LINE__`, expected return words, and one input argument word pair.
- Invalid input rows use expected error metadata and a placeholder expected result, while valid rows encode the expected single-precision `logf` result promoted into the harness comparison representation.
- `0,};` is the required table terminator.
- `test_logf(m)` calls `run_vector_1(m, logf_vec, (char *)(logf), "logf", "ff");`.

## Control Flow

When invoked, `test_logf(m)` delegates all execution to `run_vector_1`. The runner iterates over `logf_vec`, decodes the argument, casts it to `float` for the `"ff"` path if it is representable, calls `logf`, and compares the result with the row's expected value.

Errors and inaccurate results are associated with the row line stored by `__LINE__` and the report name `"logf"`.

## Dependencies

- Local dependency: `test.h`.
- Harness dependency: `run_vector_1`, including float argument gating through `FLT_MAX` in the `"ff"` case.
- Math dependency: the `logf` symbol under test.
- Format dependency: row words must be interpreted consistently by the harness's IEEE shape helpers.

## Integration Points

- `test_logf(m)` is the callable test entry point.
- `math.c` calls `test_logf(0)` from `test_math()`.
- The `"logf"` label feeds harness diagnostics.
- The `"ff"` signature integrates this table with the float-return/float-argument branch of `run_vector_1`.

## Risks

- Float results are tested through a double-oriented row representation, so descriptor accuracy is essential.
- Active error checking for `errno` and legacy math errors is disabled in the harness section visible in `math.c`; negative-domain rows may therefore provide weaker signals than the metadata suggests.
- The table's expected precision differs from `log_vec.c`; copying rows between double and float files would be unsafe.
- Raw hex edits are difficult to review and can silently change test semantics.
- The legacy wrapper style can trigger modern compiler diagnostics even when behavior matches the rest of the test suite.

## Test/Build Signals

- The source has 288 lines, starts `logf_vec[]` at line 2, terminates the table at line 287, and defines `test_logf(m)` at line 288.
- `test_math()` in `math.c` calls `test_logf(0)`.
- The primary runtime signal is the vector harness's magnitude-of-error comparison for the `"logf"` test name.
