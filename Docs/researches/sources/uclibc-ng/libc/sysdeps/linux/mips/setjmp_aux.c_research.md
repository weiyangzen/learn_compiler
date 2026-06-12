# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/setjmp_aux.c

## Purpose

This file contains auxiliary MIPS setjmp support that complements the assembly save/restore routines.

## Important APIs and Data Structures

Important APIs are the helper routines or aliases used by `setjmp.S` and `__longjmp.c`; the file operates on the MIPS `__jmp_buf` layout from `bits/setjmp.h`.

## Control Flow

Control flow is limited to the support path invoked after assembly has saved the machine register state, handling remaining C-level setjmp bookkeeping such as signal-mask decisions or ABI-specific state.

## Dependencies

It depends on `<setjmp.h>`, uClibc feature macros, and the MIPS jump-buffer structure shared with the assembly files.

## Integration Points

It integrates `_setjmp`, `setjmp`, `sigsetjmp`, `and longjmp` into one consistent MIPS implementation.

## Risks

Any mismatch with the assembly register-save layout can corrupt saved state. Signal-mask behavior must match the public difference between `_setjmp` and `setjmp`.

## Test/Build Signals

Build signals are compilation from `Makefile.arch`. Runtime signals are setjmp family tests, signal-mask preservation checks, and callee-saved register preservation.
