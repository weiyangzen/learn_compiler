# Research: sources/newlib-cygwin/newlib/libm/test/log10_vec.c

## Purpose

`log10_vec.c` is a Newlib libm vector-test source for the double-precision base-10 logarithm function `log10`. It defines encoded expected results for a one-argument logarithm test and exposes `test_log10(m)` to run those cases through the shared vector harness.

The table explicitly includes negative-domain rows. Those rows encode a visible expected value of `64.0000` in comments and metadata such as `64,13,37`, while positive-domain rows encode ordinary `log10(x)` results over small and larger positive arguments.

## Important APIs/Data Structures

- `#include "test.h"` is the only include.
- `one_line_type log10_vec[]` is the vector data table.
- Each row contains metadata, `__LINE__`, expected double result words, and one double input argument.
- Negative input rows at the beginning and later negative wider samples use domain/error-style metadata `64,13,37`.
- Valid positive rows generally use `64,0,123` metadata.
- The table terminates with `0,};`.
- `test_log10(m)` calls `run_vector_1(m,log10_vec,(char *)(log10),"log10","dd");`.

## Control Flow

The file has no executable control flow beyond the wrapper. `test_log10(m)` passes the table, target symbol, display name, and `"dd"` descriptor to `run_vector_1`.

The harness decodes one double argument per row, calls `log10`, compares the double result with the encoded expected words, and stops at the sentinel. The embedded `__LINE__` field identifies failing rows.

## Dependencies

- `test.h`, visible from the include.
- `run_vector_1`, visible from the wrapper.
- The `log10` math symbol.
- The common vector-row format.

No additional source files are directly referenced by this test vector source.

## Integration Points

- `log10_vec` is the table consumed by the vector harness.
- `test_log10(m)` is the callable entry point.
- `"log10"` is the report label.
- `"dd"` declares a double return and one double argument.

## Risks

- Domain-error rows depend on harness interpretation of both the expected value words and the metadata fields.
- The same decimal comment value `64.0000` appears across invalid-input rows, so comments alone do not explain the intended error semantics.
- The hex words are the authoritative test payload and are easy to corrupt in review.
- The `"dd"` descriptor must stay synchronized with row layout and the `log10` target.
- The sentinel is required for safe table traversal.
- The wrapper uses legacy C syntax and a `(char *)` cast for the target function pointer.

## Test/Build Signals

- The file has 288 lines.
- `log10_vec` starts at line 2 and terminates at line 287.
- There are 284 brace-started vector rows before the sentinel.
- The direct test signal is `test_log10(m)` on line 288 invoking `run_vector_1` with `"log10"` and `"dd"`.
