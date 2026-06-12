# Research: sources/newlib-cygwin/newlib/libm/test/log2f_vec.c

## Purpose

`log2f_vec.c` is a Newlib libm vector-test source for the single-precision `log2f` function. It contains precomputed expected results and input values encoded as raw IEEE word pairs, then exposes a small wrapper that lets the shared vector harness run the table.

The file is test data, not a logarithm implementation. Its rows cover positive finite inputs across a broad range, including values below and above 1.0, so the harness can check negative, zero-adjacent, and positive base-2 logarithm results for the float entry point.

## Important APIs/Data Structures

- `#include "test.h"` provides `one_line_type`, the vector-runner declaration, and shared test infrastructure used by this generated-style file.
- `one_line_type log2f_vec[]` is the central table. Each non-sentinel row stores tolerance/status metadata, `__LINE__`, the expected result as two 32-bit words, and one encoded input argument.
- The row shape matches a one-argument function even though float values are carried through the same double-word representation used by the harness.
- `0,};` terminates the table; `run_vector_1` relies on the `line` field becoming zero to stop iteration.
- `test_log2f(m)` is the exported wrapper and calls `run_vector_1(m, log2f_vec, (char *)(log2f), "log2f", "ff");`.

## Control Flow

There is no internal algorithmic control flow in the table. At runtime, the broader math test driver or another caller invokes `test_log2f(m)`. The wrapper passes the vector array, the `log2f` symbol, a report name, and the `"ff"` signature to `run_vector_1`.

The shared runner decodes each input word pair to a double, casts it to float for the `"ff"` path when it is within `FLT_MAX`, calls `log2f`, promotes the returned float to double for comparison, and checks it against the expected encoded result. Diagnostics point back to the row's `__LINE__`.

## Dependencies

- Local dependency: `test.h`.
- Harness dependency: `run_vector_1`, which understands the `one_line_type` layout and `"ff"` signature.
- Math dependency: the Newlib/libm `log2f` function under test.
- Data dependency: exact interpretation of high and low 32-bit words through the harness's IEEE double shape helpers.

The file does not include `<math.h>` itself; it relies on the test harness header environment for declarations.

## Integration Points

- `test_log2f(m)` is consumed by the aggregate math-vector driver in `math.c`, where `test_math()` calls `test_log2f(0)`.
- The `"log2f"` string is the function name used in harness reporting and generated-vector output.
- The `"ff"` signature is the contract that this wrapper tests one float input and one float return.
- The table's sentinel integrates with the `while (p->line)` loop in `run_vector_1`.

## Risks

- The table is dense hexadecimal data; changing one word can corrupt an expected value or input while leaving the file syntactically valid.
- The `"ff"` descriptor must remain synchronized with the target function and row layout. A wrong descriptor would make the harness call the function with the wrong ABI shape.
- `log2f` has domain-sensitive behavior for non-positive inputs, infinities, and NaNs. This file's visible data is mainly finite positive coverage, so special cases may depend on other tests.
- The wrapper uses old-style K&R syntax and casts a function pointer to `char *`, matching the legacy harness style but potentially warning on stricter compilers.
- The raw-word representation assumes the harness's word ordering and floating-point format match the generated data.

## Test/Build Signals

- The source has 402 lines, starts the table at line 2, ends the table with `0,};` at line 401, and defines `test_log2f(m)` at line 402.
- Runtime pass/fail signal comes from `run_vector_1` comparing `log2f` outputs against `log2f_vec`.
- `math.c` includes `test_log2f(0)` in the `test_math()` sequence, showing this wrapper is part of the aggregate libm vector test flow.
