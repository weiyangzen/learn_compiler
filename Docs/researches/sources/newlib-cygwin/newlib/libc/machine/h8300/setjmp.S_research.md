# Research: sources/newlib-cygwin/newlib/libc/machine/h8300/setjmp.S

## Purpose
Implements H8/300 `_setjmp` and `_longjmp` for classic, H8300H/S, and H8SX variants.

## Important APIs/Data Structures
Exports `_setjmp` and `_longjmp`. The saved buffer contains stack pointer/return address context plus `er6-er4` or `r7-r4` depending on CPU width.

## Control Flow
`_setjmp` saves the relevant registers and the return address from the stack, then returns zero. `_longjmp` restores registers, writes the saved return address back to the stack, returns the requested value or one if zero, and `rts` resumes.

## Dependencies
Depends on `setarch.h`, H8 architecture macros, `__INT_MAX__` for return-value width, and matching `jmp_buf` layout.

## Integration Points
Built by H8 `Makefile.inc` as target nonlocal jump support.

## Risks
Risks include differences between H8SX and H8300H/S stack access, 16-bit versus 32-bit `int` return values, and restoring the stack return address correctly.

## Test/Build Signals
Build across H8 variants and int-width modes. Runtime tests should verify zero conversion, return address restoration, and callee register preservation.
