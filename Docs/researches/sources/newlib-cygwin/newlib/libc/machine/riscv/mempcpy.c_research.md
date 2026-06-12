# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/mempcpy.c

## Purpose
Provides the C-side selection for GNU `mempcpy`.

## Important APIs/Data Structures
Includes generic `../../string/mempcpy.c` unless vector assembly is selected.

## Control Flow
Preprocessor dispatch only; no local runtime algorithm in vector mode.

## Dependencies
Depends on size/speed macros and `__riscv_vector`.

## Integration Points
Pairs with `mempcpy-asm.S`, which returns `dst + n`.

## Risks
Risk is symbol-selection drift versus the assembly guard.

## Test/Build Signals
Build and link should expose exactly one `mempcpy`; tests should verify return pointer and copied bytes.
