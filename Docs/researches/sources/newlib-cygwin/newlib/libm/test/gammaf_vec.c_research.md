# Research: sources/newlib-cygwin/newlib/libm/test/gammaf_vec.c

## Purpose

`gammaf_vec.c` is a Newlib libm vector-test data source for the single-precision `gammaf` function. It defines a `one_line_type gammaf_vec[]` table of expected results and one input argument per case, then exposes `test_gammaf(m)` as the adapter used by the shared vector-test harness.

The file is regression data, not the `gammaf` implementation. Its rows cover a dense sweep around negative and positive fractional inputs, near-zero inputs, and a coarser range out to about `29.5`, with expected return values stored as hexadecimal floating-point words.

## Important APIs/Data Structures

- `#include "test.h"` supplies `one_line_type`, `run_vector_1`, and the test declarations used by this generated-style vector source.
- `one_line_type gammaf_vec[]` is the central data structure. It contains 284 braced vector rows followed by a `0,};` sentinel.
- Each row begins with metadata fields and `__LINE__`, followed by two 32-bit words for the expected result and two 32-bit words for the input argument.
- The first field varies across rows, commonly small values such as `0`, `1`, `9` through `17`, and other tolerances/status metadata consumed by the harness.
- Inline comments mirror the numeric case in human-readable form, for example `expected=f(input)`, while the authoritative data remains the hex words.
- `test_gammaf(m)` calls `run_vector_1(m, gammaf_vec, (char *)(gammaf), "gammaf", "ff");`.

## Control Flow

There is no internal branching in this source. At runtime:

1. The broader math test driver calls `test_gammaf(m)`.
2. `test_gammaf` passes the table, target function pointer, display name, and `"ff"` signature to `run_vector_1`.
3. `run_vector_1` walks `gammaf_vec` until the sentinel row.
4. For each row, the harness decodes one float input, calls `gammaf`, and compares the float result against the encoded expected value using the row metadata.
5. Failures can be tied back to the stored `__LINE__` value.

## Dependencies

- Local header dependency: `test.h`.
- Harness dependency: `run_vector_1`.
- Math dependency: the Newlib/libm `gammaf` symbol under test.
- Data-format dependency: the common `one_line_type` layout and `"ff"` descriptor must agree on one float return value and one float argument.

The file has no standalone includes for math declarations; the visible dependency boundary is intentionally centralized through `test.h`.

## Integration Points

- The exported wrapper is `test_gammaf(m)`.
- The harness report label is `"gammaf"`.
- The signature descriptor is `"ff"`, matching float return and float input semantics.
- The table sentinel `0,};` is the integration contract for iteration termination.
- This file follows the same `*_vec.c` pattern as neighboring libm vector files, so it integrates through the shared test driver and build list rather than through direct application code.

## Risks

- A single changed hex word can alter an expected value or input while leaving the file syntactically valid.
- The row comments are helpful but non-authoritative; they can drift from the encoded words.
- The `0,};` sentinel is required. If it is removed or corrupted, the harness may read past the table.
- The wrapper uses old-style K&R syntax and casts `gammaf` to `char *`, which matches this legacy harness but may trigger diagnostics under stricter compiler settings.
- The `"ff"` descriptor must stay synchronized with the row layout and target function. A mismatch would make the harness decode the vector incorrectly.
- `gammaf` behavior is singular near non-positive integers and sensitive near zero; this table includes near-zero and negative ranges, but special NaN/infinity coverage may be elsewhere.

## Test/Build Signals

- The source has 288 lines. It starts the table at line 2, terminates it at line 287, and defines `test_gammaf(m)` at the end.
- The table contains 284 braced vector entries plus a sentinel.
- Runtime failures should appear under the `"gammaf"` label and point to the vector row line via `__LINE__`.
- A useful validation after changing this file is to compile the Newlib libm test target that includes `gammaf_vec.c` and run the vector test path that invokes `test_gammaf`.
