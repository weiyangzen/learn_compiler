# Research: sources/newlib-cygwin/newlib/libc/stdbit/stdc_bit_width.c

## Purpose
Implements C23 `stdc_bit_width_*` functions for unsigned char, unsigned short, unsigned int, unsigned long, and unsigned long long.

## Important APIs/Data Structures
`stdc_bit_width_*` width-specialized entry points, `<stdbit.h>` declarations, width macros from `stdbit_internal.h`, and GCC/Clang bit builtins.

## Control Flow
Each entry point returns zero for x == 0 and otherwise subtracts leading-zero count from the type width.

## Dependencies
`limits.h` where needed, `<stdbit.h>`, `stdbit_internal.h`, and compiler builtins such as `__builtin_clz`, `__builtin_ctz`, and `__builtin_popcount` families.

## Integration Points
Exported through libc as part of the C23 `<stdbit.h>` implementation and listed by `stdbit/Makefile.inc`.

## Risks
Bit builtins are undefined for certain zero/all-ones inputs, so the guards are part of the semantic contract. Narrow types rely on integer promotion and explicit offsets/masks to report the source type width, not `int` width.

## Test/Build Signals
Tests should cover zero, one, powers of two, max values, all-ones/all-zeros, narrow type promotion, and boundary values near overflow.
