# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/strcpy.c

## Purpose
Defines RISC-V `strcpy` using the shared optimized copy helper.

## Important APIs/Data Structures
Exports `strcpy(char *dst, const char *src)` and calls `__libc_strcpy(dst, src, true)` so the return value is the original destination pointer.

## Control Flow
Runtime flow is delegated to the helper, which may word-copy then finish bytewise or use a simple byte loop in size-oriented builds.

## Dependencies
Includes `stdbool.h` and `rv_string.h`.

## Integration Points
Shares the same implementation core as `stpcpy.c` but selects C standard `strcpy` return semantics.

## Risks
Risks are inherited from `__libc_strcpy`, especially unaligned word reads and null-byte detection.

## Test/Build Signals
Tests should verify return value, copied terminator, long strings spanning multiple words, and misaligned addresses.
