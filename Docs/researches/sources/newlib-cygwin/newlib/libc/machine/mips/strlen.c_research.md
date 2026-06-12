# Research: sources/newlib-cygwin/newlib/libc/machine/mips/strlen.c

## Purpose

`strlen.c` provides MIPS-specific `strlen` code, using a simple C loop for MIPS16 and inline assembly for normal 32-bit or 64-bit MIPS.

## Important APIs and Data Structures

The exported API is `size_t strlen(const char *)`. The assembly variants use argument register `$4`, return register `$2`, temporary `$3`, and either `addiu/subu` or `daddiu/dsubu` depending on pointer width.

## Control Flow

The MIPS16 path increments a C pointer until it sees NUL. The 32-bit and 64-bit assembly paths initialize the return base to `str + 1`, loop with `lbu`, advance the pointer, branch while nonzero, and subtract to produce the length excluding the terminator.

## Dependencies

It depends on `<stddef.h>`, `<string.h>`, `__mips16`, `__mips64`, and `_R3000` for an inserted delay-slot `nop`.

## Integration Points

The file is selected by MIPS `Makefile.inc` as the libc `strlen`. It intentionally favors a simple byte loop because the comment says some MIPS chips outperform more complex C versions.

## Risks

The primary risk is inline assembly syntax and delay-slot behavior across assemblers and ISA modes. The implementation reads exactly one byte beyond the last non-NUL character, which is required to observe the terminator.

## Test and Build Signals

Build signals include correct compilation for MIPS16, 32-bit, 64-bit, and R3000 variants. Runtime tests should cover empty strings, one-character strings, long strings, and pointer-width variants.
