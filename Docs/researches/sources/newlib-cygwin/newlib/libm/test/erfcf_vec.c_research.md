# Research: sources/newlib-cygwin/newlib/libm/test/erfcf_vec.c

## Purpose

`erfcf_vec.c` supplies single-precision complementary error-function fixtures. It verifies `erfcf` behavior for negative inputs, transition-region values, and large positive inputs that should round to zero in float precision.

## Important APIs/Data Structures

- `one_line_type erfcf_vec[]` holds the encoded rows. Each row contains tolerance metadata, `__LINE__`, expected result words, and input words.
- Large positive rows near `21.0` through `29.5` expect zero, reflecting float-precision tail underflow or saturation behavior for `erfcf`.
- `test_erfcf(m)` dispatches with `run_vector_1(m, erfcf_vec, (char *)(erfcf), "erfcf", "ff")`.
- The `"ff"` signature identifies a float-returning one-argument float function.

## Control Flow

There is no local loop in the file. The test harness calls `test_erfcf`, and `run_vector_1` handles row iteration, float input reconstruction, function invocation, tolerance comparison, and sentinel detection.

## Dependencies

The file depends on `test.h` for `one_line_type`, `run_vector_1`, and the encoded table contract. It depends on a linked `erfcf` implementation. The rows assume the harness handles the float-oriented `"ff"` signature correctly despite the table's two-word storage format.

## Integration Points

`test_erfcf` integrates the table into the libm test executable. The file pairs with `erff_vec.c` for float error-function coverage and with `erfc_vec.c` for double-versus-float comparison of complementary behavior.

## Risks

Float tail behavior can collapse to zero earlier than double behavior, so expected values are precision-specific. Rounding and underflow policy changes can affect the large-input rows. Any mismatch between the `"ff"` signature and the actual `erfcf` ABI will produce invalid results.

## Test/Build Signals

Build signals are successful compilation and linkage to `erfcf` and `run_vector_1`. Runtime signals include correct handling of negative values above one, transition values, and large positive zero-result cases, with failures reported by source line.
