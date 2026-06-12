# Research: sources/newlib-cygwin/newlib/libm/test/y0_vec.c

## Purpose

`y0_vec.c` defines the double-precision vector table for the Bessel function `y0`. It provides 284 encoded input/expected-output rows and a `test_y0` wrapper for the generic libm vector runner.

The table includes many negative-domain inputs, positive fractional inputs, selected constants, and wider positive values. Negative-domain rows encode expected error behavior through the vector metadata.

## Important APIs and Data Structures

- `#include "test.h"` supplies `one_line_type` and the runner interface.
- `one_line_type y0_vec[]` is the global vector table.
- Rows contain tolerance metadata, an errno/error metadata field, `merror`, `__LINE__`, expected result words, and input words.
- The table has 284 rows; 143 rows use error metadata `13` and 141 use `0`.
- `0,};` terminates the table.
- `test_y0(m)` calls `run_vector_1(m, y0_vec, (char *)(y0), "y0", "dd")`.

## Control Flow

`test_y0` delegates to `run_vector_1`. The runner decodes each double input, calls `y0`, and compares the output plus any expected error behavior represented by the row metadata.

The earliest rows cover negative inputs around `-1.2` upward and expect the encoded `64.0000` placeholder with error metadata. Later rows include ordinary positive-domain results, including oscillating values at larger inputs.

## Dependencies

- `test.h` and the shared vector runner.
- The libm symbol `y0`.
- Harness interpretation of Bessel-domain error metadata and `"dd"` double signature.

Only listed files were researched.

## Integration Points

`test_y0` is the libm-suite entry point for this vector. It relies on the shared runner for iteration and diagnostics, using `"y0"` and each row's `__LINE__`.

The file pairs with `y0f_vec.c`, which tests the single-precision `y0f` path with the same generated-table structure.

## Risks

- Bessel `y0` has domain errors for nonpositive inputs; the exact errno/math-error expectations are harness-specific.
- Expected values are bit-level constants and may vary with libm algorithm choices.
- Function pointer casting and old-style wrapper syntax are legacy C portability concerns.
- The comments show rounded decimal values and should not be used to regenerate exact expected words.

## Test and Build Signals

Build success requires `y0` and the vector harness. Runtime success is `test_y0` passing all 284 rows, including negative-domain rows and positive oscillatory outputs. Failures should identify `"y0"` and the row line.
