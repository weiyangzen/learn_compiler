# Research: sources/newlib-cygwin/newlib/libc/machine/cris/setjmp.c

## Purpose
Implements CRIS `setjmp` and `longjmp` using inline assembly tailored to CRIS ABI variants.

## Important APIs/Data Structures
Exports `setjmp(jmp_buf)` and `longjmp(jmp_buf, int)`. The documented `jmp_buf` layout stores PC, SP, callee-saved/general registers, SRP, and CCR depending on architecture mode.

## Control Flow
`setjmp` writes a resume label/PC, stack pointer, registers, and status fields into the buffer and returns zero. `longjmp` optionally patches the saved return register when `val` is nonzero, restores status/registers, and jumps through the saved PC so `setjmp` appears to return again.

## Dependencies
Depends on `<setjmp.h>`, GCC inline assembly, CRIS architecture macros such as `__arch_common_v10_v32`, `__arch_v32`, and `__PIC__`, plus exact `jmp_buf` sizing.

## Integration Points
Built by the CRIS make fragment and provides target nonlocal jumps for libc and applications.

## Risks
Risks include inline assembly constraints, PIC versus non-PIC PC materialization, architecture-mode register ordering, and the mandated zero-to-one conversion in `longjmp`.

## Test/Build Signals
Build across CRIS v10/v32/PIC variants if supported. Runtime tests should verify return values, restored SP, callee-saved registers, and nested jumps.
