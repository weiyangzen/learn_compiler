# Research: sources/newlib-cygwin/newlib/libm/test/y1f_vec.c

## Purpose
This file provides float-oriented test vectors for the single-precision Bessel function `y1f`. It mirrors the `y1` coverage but uses tolerances and expected encodings appropriate for float results.

## Important APIs/Data Structures
The key object is `one_line_type y1f_vec[]`. Rows encode tolerance metadata, `__LINE__`, expected output words, and one input argument. The callable hook is `test_y1f(m)`, which invokes `run_vector_1(m, y1f_vec, (char *)(y1f), "y1f", "ff")`.

## Control Flow
The file is consumed by the libm vector harness. `test_y1f` hands the whole table to `run_vector_1`; the runner processes rows until the `0,` sentinel. The data includes negative-domain rows and representative positive-domain rows.

## Dependencies
It includes `test.h` and depends on the newlib/libm `y1f` symbol. The `"ff"` signature tells the harness to call a float-returning function with a float argument.

## Integration Points
The vector is part of the generated libm test corpus. It is not an independent executable; it relies on the common libm test driver for row decoding, invocation, and result comparison.

## Risks
The vector values are hand/generated constants; accidental edits can silently change expected accuracy. The file relies on old-style function syntax and on the harness's interpretation of the `one_line_type` layout.

## Test/Build Signals
Successful integration is visible as a passing `y1f` vector test. Failures around negative inputs usually indicate domain/error behavior changes, while failures on positive rows indicate precision or rounding differences.
