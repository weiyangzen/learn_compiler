# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/setjmp.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/setjmp.S` provides the setjmp implementation for uClibc-ng on alpha. The file is assembled into libc or startup/runtime objects where the ABI requires hand-written register, stack, syscall, or entry-sequence handling.

## Important APIs/Data Structures

- Includes: `<jmpbuf-offsets.h>`.
- Defines macros/constants such as `a0`, `FRAME`.
- Assembly labels/entry points include `__sigsetjmp`, `$sigsetjmp_local`, `_setjmp`, `setjmp`.

## Control Flow

The assembly saves or restores callee-saved register state according to the architecture jmp buffer offsets. BSD wrappers pass a fixed signal-mask-save argument before tail-calling the shared setjmp implementation.

## Dependencies

This file depends on preprocessor includes `<jmpbuf-offsets.h>`; architecture assembler syntax, register ABI, and uClibc symbol/hidden-alias macros.

## Integration Points

The object links into the alpha libc/startup/sysdeps archive and is selected instead of generic C code where the ABI requires exact registers, stack shape, or entry naming.

## Risks

- Assembly code has little type checking; register naming, stack alignment, global pointer setup, and hidden-symbol calls must match the target ABI exactly.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Assembler/link tests should verify exported symbol names, hidden aliases, relocation model, and absence of unresolved syscall/error-handler symbols.
- Runtime signals include setjmp/longjmp round trips, signal-mask behavior for BSD variants, and unwinder interaction across saved frames.
