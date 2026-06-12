# Research: sources/newlib-cygwin/newlib/libm/test/acosh_vec.c

## Purpose

`acosh_vec.c` supplies the double-precision vector table for validating Newlib libm's `acosh` implementation. It is not an implementation of inverse hyperbolic cosine; it is generated test data consumed by the shared libm vector runner.

The file exercises the `acosh` domain boundary at `x == 1`, invalid inputs below one, ordinary positive inputs above one, selected angle-like constants, and a wider sweep from negative to positive magnitudes.

## Important APIs/Data Structures

- Includes `test.h`, which provides `one_line_type` and the `run_vector_1` test harness entry point.
- Defines `one_line_type acosh_vec[]`, a 284-entry table followed by `0,};`.
- Each row stores tolerance/metadata fields, `__LINE__`, expected result words, and input argument words. The comments decode the row as `expected=f(input)`.
- Defines `test_acosh(m)`, which calls `run_vector_1(m, acosh_vec, (char *)(acosh), "acosh", "dd")`.
- The `"dd"` signature marks a double-returning function with a double input.

## Control Flow

The file has no internal branching. Test execution enters through `test_acosh(m)`, which passes the vector table and the `acosh` function pointer to `run_vector_1`. The harness iterates table rows until the zero sentinel, calls `acosh` on each encoded input, and compares the encoded result against the expected words using the row tolerance and exception metadata.

The early rows cover invalid values from about `-1.2` through values below `1.0`, using expected `64.0000` plus exception metadata. Rows at and above `1.0` switch to valid acosh outputs, for example a near-zero result at `f(1.00000)` and increasing values through `f(29.5000)`.

## Dependencies

This file depends on:

- `test.h` for the vector row type and runner declaration.
- The libm `acosh` symbol.
- The shared vector encoding convention used by neighboring Newlib libm tests.
- The compiler preserving `__LINE__` values so failures point back to the exact generated row.

## Integration Points

`test_acosh` is the integration point used by the libm test driver. The table belongs with the other generated `_vec.c` files under `newlib/libm/test`, all of which expose one `test_<function>` wrapper and use `run_vector_1`.

The encoded input/result words make this file architecture-sensitive in the same way as the surrounding vector tests: the harness must interpret them as IEEE double components.

## Risks

- `acosh` is only defined for `x >= 1`; many rows deliberately expect domain errors below that boundary. Changes to exception handling, errno behavior, or NaN normalization can affect these cases.
- The `x == 1` row expects an extremely small non-negative result rather than a broad textual assertion, so rounding and encoding details matter.
- The table uses a plain zero sentinel after aggregate initializers. Truncating or reformatting near the end can make the harness read past the table.
- The wrapper casts `acosh` to `char *`, matching older test harness style; modern prototypes may warn if declarations from `test.h` or libm headers shift.

## Test/Build Signals

Build success requires `test.h`, `one_line_type`, `run_vector_1`, and `acosh` to be visible when this generated file is compiled with the rest of the libm test suite. Runtime success is indicated by `test_acosh` consuming all 284 rows, reporting expected domain failures for inputs below `1`, and matching double outputs for valid values from `1.0` through `29.5`.
