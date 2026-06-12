# Research: sources/newlib-cygwin/newlib/libm/test/log2_vec.c

## Purpose

`log2_vec.c` is a Newlib libm vector-test source for the double-precision base-2 logarithm function `log2`. It provides an encoded table of positive-input expected results and a `test_log2(m)` wrapper for the shared vector harness.

Unlike the `log10` and `log1p` tables in this work item, this file's visible rows are positive-domain cases. The table starts at small positive values, crosses `1.0`, and continues through a dense positive range, exercising negative, near-zero, and positive `log2(x)` results.

## Important APIs/Data Structures

- `#include "test.h"` is the only include.
- `one_line_type log2_vec[]` is the central data table.
- Each populated row stores metadata, `__LINE__`, expected double result words, and one double input argument.
- Visible populated rows use `62,0,123` metadata.
- The file ends the table with `0,};`.
- `test_log2(m)` calls `run_vector_1(m,log2_vec,(char *)(log2),"log2","dd");`.

## Control Flow

The wrapper `test_log2(m)` invokes `run_vector_1` with the mode, vector table, `log2` function pointer, test label, and `"dd"` signature.

The harness walks each table row, decodes one double argument, calls `log2`, checks the double result against the encoded expected value, and stops at the sentinel. `__LINE__` provides row-level diagnostic context.

## Dependencies

- `test.h`, visible from the include.
- `run_vector_1`, visible from the wrapper call.
- The `log2` math symbol.
- The common vector-test row encoding.

No other source-level dependencies are visible in this file.

## Integration Points

- `log2_vec` is the table consumed by the vector harness.
- `test_log2(m)` is the callable entry point.
- `"log2"` is the harness report label.
- `"dd"` declares a double return and one double input argument.

## Risks

- The table has many unlabeled dense positive cases, so a changed word can be difficult to detect visually.
- `log2` results around `1.0` are small and precision-sensitive; comments are absent in this file, leaving the hex data as the only source of truth.
- The descriptor `"dd"` must stay aligned with the table and `log2` prototype.
- The table assumes the harness decodes two-word double values in the intended order.
- Corrupting the sentinel can lead to an out-of-bounds table walk.
- The old-style wrapper and `(char *)` function-pointer cast are legacy harness details that can interact poorly with strict warnings.

## Test/Build Signals

- The file has 400 lines.
- `log2_vec` starts at line 2 and terminates at line 399.
- There are 396 brace-started vector rows before the sentinel.
- The direct test signal is `test_log2(m)` on line 400 invoking `run_vector_1` with `"log2"` and `"dd"`.
