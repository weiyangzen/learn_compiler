# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/stpcpy.c

## Purpose
Defines RISC-V `stpcpy` using the shared string-copy helper.

## Important APIs/Data Structures
Exports `stpcpy(char *dst, const char *src)` and calls `__libc_strcpy(dst, src, false)` so the return value is the terminating NUL address.

## Control Flow
Runtime flow is entirely delegated to `rv_string.h`; this file selects the return convention.

## Dependencies
Includes `stdbool.h` and `rv_string.h`.

## Integration Points
Shares optimized copy behavior with `strcpy.c` while exposing GNU `stpcpy` semantics.

## Risks
Risk is limited to return-pointer semantics and inherited helper alignment/null-detection risks.

## Test/Build Signals
Tests should verify copied content and return pointer for empty, short, long, aligned, and misaligned strings.
