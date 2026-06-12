# Research: sources/newlib-cygwin/newlib/libm/test/cosh_vec.c

## Purpose

`cosh_vec.c` provides double-precision hyperbolic cosine fixtures for the newlib libm test harness. It records expected `cosh` outputs for a range of negative, near-zero, small positive, and larger positive inputs, then registers those fixtures through `test_cosh`.

## Important APIs/Data Structures

- `one_line_type cosh_vec[]` is the vector table. Rows encode tolerance/metadata, the source `__LINE__`, the expected double result as two 32-bit words, and the input double as two 32-bit words.
- The table emphasizes symmetry around zero for small arguments and growth behavior for larger positive arguments.
- `test_cosh(m)` calls `run_vector_1(m, cosh_vec, (char *)(cosh), "cosh", "dd")`.
- The `"dd"` signature tells the harness to call a double-returning function with one double argument.

## Control Flow

The file has only table initialization plus the wrapper. Test execution enters through `test_cosh`, then `run_vector_1` walks `cosh_vec` until its `0,` sentinel. For each row, the runner reconstructs the input, calls `cosh`, and compares the returned double against the expected word pattern using the row's tolerance metadata.

## Dependencies

The file depends on `test.h` for `one_line_type`, `run_vector_1`, and harness conventions. It depends on a linked `cosh` implementation from libm. The encoded double words depend on the harness interpreting the fixture layout consistently with the target floating-point representation.

## Integration Points

`test_cosh` integrates this file into the libm test suite. The `cosh_vec` symbol is consumed only by the vector runner through that wrapper. `__LINE__` is embedded in every row so the shared diagnostics can identify the failing fixture location.

## Risks

Because `cosh` grows quickly, large-input rows are sensitive to overflow boundaries and rounding behavior. The word-level encoding is fragile across harness layout changes. If the `"dd"` signature or function pointer cast is wrong, the runner will call the function with the wrong ABI. The old-style `test_cosh(m)` definition also relies on legacy declarations supplied elsewhere.

## Test/Build Signals

Build signals include successful compilation against `test.h` and link resolution for `cosh` and `run_vector_1`. Runtime signals include line-specific pass/fail reporting from `run_vector_1`, correct handling of the terminating sentinel, and expected behavior across both small symmetric cases and larger exponential-growth cases.
