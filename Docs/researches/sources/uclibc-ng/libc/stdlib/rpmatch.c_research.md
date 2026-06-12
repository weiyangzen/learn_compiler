# Research: sources/uclibc-ng/libc/stdlib/rpmatch.c

## Purpose

`sources/uclibc-ng/libc/stdlib/rpmatch.c` is a thin selector file that builds `rpmatch` from `stdlib.c` by defining `L_rpmatch`.

## Important APIs and Data Structures

The exported API is `rpmatch`. Important implementation details live in the selected `stdlib.c` block; this file contributes the selector and include boundary.

## Control Flow

The control flow is preprocessor-driven: `L_rpmatch` activates one function body in `stdlib.c`, and all runtime behavior comes from that selected body.

## Dependencies

Direct dependency: `"stdlib.c"` The resulting object also depends on the headers and configuration gates used by `stdlib.c` for the selected block.

## Integration Points

It integrates with the uClibc stdlib build model where many small source files compile different `stdlib.c` sections into separate libc symbols. The report target is the object for `rpmatch` rather than a standalone implementation file.

## Risks

The main risk is selector drift: changing the `L_*` macro, include order, or shared implementation guards can silently build the wrong symbol or no symbol. Conversion wrappers also carry locale, overflow, and end-pointer compatibility risk.

## Test and Build Signals

Build signals are successful compilation of this object in the stdlib directory and ABI checks that the expected symbol is exported. Runtime tests should cover normal input, boundary values, invalid input, and end-pointer behavior for the selected API.
