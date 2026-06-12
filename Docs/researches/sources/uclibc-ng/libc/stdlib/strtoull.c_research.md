# Research: sources/uclibc-ng/libc/stdlib/strtoull.c

## Purpose

`sources/uclibc-ng/libc/stdlib/strtoull.c` is the narrow-string conversion wrapper for `strtoull`. It reuses `stdlib.c` by defining `L_strtoull` instead of carrying a separate parser implementation.

## Important APIs and Data Structures

The important API is `strtoull`, with shared conversion helpers in `stdlib.c` handling base detection, sign parsing, end-pointer updates, and overflow behavior.

## Control Flow

The compiler sees `L_strtoull` before `stdlib.c`; only the matching conversion block is active, so runtime flow is delegated to the shared scanner and range-checking code.

## Dependencies

Direct dependency: `"stdlib.c"` The resulting object also depends on the headers and configuration gates used by `stdlib.c` for the selected block.

## Integration Points

It integrates with the uClibc stdlib build model where many small source files compile different `stdlib.c` sections into separate libc symbols. The report target is the object for `strtoull` rather than a standalone implementation file.

## Risks

The main risk is selector drift: changing the `L_*` macro, include order, or shared implementation guards can silently build the wrong symbol or no symbol. Conversion wrappers also carry locale, overflow, and end-pointer compatibility risk.

## Test and Build Signals

Build signals are successful compilation of this object in the stdlib directory and ABI checks that the expected symbol is exported. Runtime tests should cover normal input, boundary values, invalid input, and end-pointer behavior for the selected API.
