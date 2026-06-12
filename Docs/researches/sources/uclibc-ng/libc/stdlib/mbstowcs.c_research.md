# Research: sources/uclibc-ng/libc/stdlib/mbstowcs.c

## Purpose

`sources/uclibc-ng/libc/stdlib/mbstowcs.c` builds the multibyte/wide-character API `mbstowcs` from the shared `stdlib.c` implementation body.

## Important APIs and Data Structures

The public API is `mbstowcs. The selected block depends on multibyte state`, `wchar_t` conversion helpers, locale encoding macros, and return conventions for invalid or incomplete sequences.

## Control Flow

Compilation defines `L_mbstowcs` and includes `stdlib.c`; the selected block performs the actual byte-to-wide or wide-to-byte conversion at runtime.

## Dependencies

Direct dependency: `"stdlib.c"` The resulting object also depends on the headers and configuration gates used by `stdlib.c` for the selected block.

## Integration Points

It integrates with the uClibc stdlib build model where many small source files compile different `stdlib.c` sections into separate libc symbols. The report target is the object for `mbstowcs` rather than a standalone implementation file.

## Risks

The main risk is selector drift: changing the `L_*` macro, include order, or shared implementation guards can silently build the wrong symbol or no symbol. Conversion wrappers also carry locale, overflow, and end-pointer compatibility risk.

## Test and Build Signals

Build signals are successful compilation of this object in the stdlib directory and ABI checks that the expected symbol is exported. Runtime tests should cover normal input, boundary values, invalid input, and end-pointer behavior for the selected API.
