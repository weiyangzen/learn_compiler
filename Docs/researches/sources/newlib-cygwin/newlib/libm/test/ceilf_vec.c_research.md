# Research: sources/newlib-cygwin/newlib/libm/test/ceilf_vec.c

## Purpose

This file is the single-precision companion to `ceil_vec.c`. It defines `ceilf_vec`, a table of expected results for the `ceilf` math function, and exposes `test_ceilf` to run the table through the shared vector-test harness.

The data exercises the same broad shape as the double `ceil` vectors: negative fractions, small positive fractions, integer crossings, pi-related inputs, and a wider set of positive and negative values. The expected behavior is upward rounding toward positive infinity for single-precision `ceilf`.

## Important APIs and Data Structures

- `#include "test.h"` supplies the harness-facing type and runner declarations.
- `one_line_type ceilf_vec[]` is the exported vector table.
- Each row includes a precision/tolerance field, bookkeeping fields, `__LINE__`, expected-result words, and input words.
- The final `0,};` sentinel ends the table.
- `test_ceilf(m)` invokes `run_vector_1(m, ceilf_vec, (char *)(ceilf), "ceilf", "ff")`.
- The `"ff"` signature string identifies a float-returning function that takes a float argument in the harness convention visible from this file.

## Control Flow

The file itself contains static data plus one wrapper. There is no local iteration. When `test_ceilf` is called, it delegates to `run_vector_1`, which is responsible for walking the table, calling `ceilf`, and comparing actual and expected results.

The table begins with negative fractional cases from around `-1.2` toward zero, continues through positive fractional cases around zero and one, then covers pi-related values and a broader range from roughly `-30.0` to `29.5`.

## Dependencies

- `test.h` for `one_line_type` and `run_vector_1`.
- The C math library symbol `ceilf`.
- Harness support for decoding `one_line_type` entries as single-precision inputs and outputs under the `"ff"` signature.

No dependencies beyond the listed source file were researched.

## Integration Points

- `test_ceilf` is the test-runner integration point for this vector table.
- The table mirrors the double `ceil` coverage while using `ceilf` and the float harness signature.
- It relies on the shared vector runner to interpret precision values that vary across rows, especially around edge cases.
- The readable comments document decimal intent, while the raw hex words are the authoritative inputs and expected outputs.

## Risks

- Some entries use non-64 tolerance/precision values, so failures may reflect precision policy as much as functional behavior.
- Because the source encodes floats through word pairs in a generic `one_line_type`, an incorrect harness signature or decoding rule would invalidate the test.
- Rows near exact integers and pi-derived constants are sensitive to the exact input bits.
- The old-style `test_ceilf(m)` definition can trip compiler configurations that reject legacy C declarations.

## Test and Build Signals

- Build passes when `ceilf`, `one_line_type`, and `run_vector_1` resolve and the file is accepted by the configured C compiler.
- Runtime success is `test_ceilf` completing all `ceilf_vec` rows without reported mismatches.
- Diagnostics should point back to the vector row through the embedded `__LINE__` values.
- The signal is deterministic vector coverage for `ceilf`, not parser, formatting, or randomized numeric behavior.
