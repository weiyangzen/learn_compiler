# Research: sources/uclibc-ng/libc/stdlib/qsort_r.c

## Purpose

`sources/uclibc-ng/libc/stdlib/qsort_r.c` is a thin selector file that builds `qsort_r` from `stdlib.c` by defining `L_qsort_r`.

## Important APIs and Data Structures

The exported API is `qsort_r`. Important implementation details live in the selected `stdlib.c` block; this file contributes the selector and include boundary.

## Control Flow

The control flow is preprocessor-driven: `L_qsort_r` activates one function body in `stdlib.c`, and all runtime behavior comes from that selected body.

## Dependencies

Direct dependency: `"stdlib.c"` The resulting object also depends on the headers and configuration gates used by `stdlib.c` for the selected block.

## Integration Points

It integrates with the uClibc stdlib build model where many small source files compile different `stdlib.c` sections into separate libc symbols. The report target is the object for `qsort_r` rather than a standalone implementation file.

## Risks

The main risk is selector drift: changing the `L_*` macro, include order, or shared implementation guards can silently build the wrong symbol or no symbol. Conversion wrappers also carry locale, overflow, and end-pointer compatibility risk.

## Test and Build Signals

Build signals are successful compilation of this object in the stdlib directory and ABI checks that the expected symbol is exported. Runtime tests should cover normal input, boundary values, invalid input, and end-pointer behavior for the selected API.
