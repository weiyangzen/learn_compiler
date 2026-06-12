# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/__longjmp.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arm/__longjmp.S` provides the   longjmp implementation for uClibc-ng on arm. The file is assembled into libc or startup/runtime objects where the ABI requires hand-written register, stack, syscall, or entry-sequence handling.

## Important APIs/Data Structures

- Includes: `<features.h>`, `<bits/arm_asm.h>`, `<bits/arm_bx.h>`.
- Publishes aliases/hidden symbols around `__longjmp`.
- Assembly labels/entry points include `__longjmp`.

## Control Flow

The assembly saves or restores callee-saved register state according to the architecture jmp buffer offsets. BSD wrappers pass a fixed signal-mask-save argument before tail-calling the shared setjmp implementation.

## Dependencies

This file depends on preprocessor includes `<features.h>`, `<bits/arm_asm.h>`, `<bits/arm_bx.h>`; architecture assembler syntax, register ABI, and uClibc symbol/hidden-alias macros.

## Integration Points

The object links into the arm libc/startup/sysdeps archive and is selected instead of generic C code where the ABI requires exact registers, stack shape, or entry naming.

## Risks

- Assembly code has little type checking; register naming, stack alignment, global pointer setup, and hidden-symbol calls must match the target ABI exactly.

## Test/Build Signals

- Cross-build uClibc for `arm` and ensure this file is compiled or installed only for the intended architecture path.
- Assembler/link tests should verify exported symbol names, hidden aliases, relocation model, and absence of unresolved syscall/error-handler symbols.
- Runtime signals include setjmp/longjmp round trips, signal-mask behavior for BSD variants, and unwinder interaction across saved frames.
