# Research: sources/newlib-cygwin/newlib/libm/test/erfc_vec.c

## Purpose

`erfc_vec.c` provides double-precision complementary error-function fixtures for newlib libm testing. It validates `erfc` across negative inputs where results are above one, ordinary transition-region inputs, and large positive inputs where results approach zero.

## Important APIs/Data Structures

- `one_line_type erfc_vec[]` is the encoded fixture table, with tolerance/metadata, source line, expected result words, and input words per row.
- The table includes large positive inputs ending with expected zero outputs, which exercise the tail behavior of `erfc`.
- `test_erfc(m)` calls `run_vector_1(m, erfc_vec, (char *)(erfc), "erfc", "dd")`.
- The `"dd"` signature selects the double/double runner behavior.

## Control Flow

The wrapper delegates all execution to the shared one-argument vector runner. `run_vector_1` walks the rows until the sentinel, reconstructs each double input, calls `erfc`, and compares the actual double result with the row's expected result using the row tolerance.

## Dependencies

The file depends on `test.h` for table and runner definitions. It depends on the target libm exporting `erfc`. The expected word encodings depend on the harness's floating-point reconstruction behavior.

## Integration Points

`test_erfc` registers this vector table with the libm tests. The table integrates with `erf_vec.c` coverage by exercising the complementary computation, especially important in ranges where `1 - erf(x)` would lose precision.

## Risks

`erfc` tail values are numerically delicate; underflow to zero, cancellation avoidance, and rounding in the transition region can differ by implementation. Large negative and positive cases require correct range handling. The old-style wrapper and function-pointer cast rely on legacy harness assumptions.

## Test/Build Signals

Build signals include successful compilation with `test.h` and link resolution for `erfc`. Runtime signals include correct nonzero tail handling before eventual zero results, line-specific diagnostics, and complete iteration to the sentinel.
