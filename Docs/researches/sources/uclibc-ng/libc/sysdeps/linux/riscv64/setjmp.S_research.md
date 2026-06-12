# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv64/setjmp.S

## Purpose
This file belongs to the `riscv64 non-local jump implementation. It defines the saved register buffer contract or assembly entry points used by setjmp`, `_setjmp`, `sigsetjmp`, `and longjmp`-family unwinding.

## Important APIs/Data Structures
- Assembly entries/macros: `_setjmp`, `setjmp`, `__sigsetjmp`.
- Aliases/visibility: `__sigsetjmp`, `_setjmp`, `__GI__setjmp`.

## Control Flow
The assembly saves or restores the ABI-defined callee-saved registers, stack pointer, program counter, and optional signal-mask/FPU state. `setjmp` returns zero on initial save; restored flow returns the caller-supplied nonzero value.

## Dependencies
Direct includes: `sysdep.h`, `sys/asm.h`. External coupling: the architecture register ABI and exact saved-state offsets shared with assembly.

## Integration Points
Exported into libc as an architecture implementation of a POSIX or Linux primitive and called directly by applications through the public libc symbol.

## Risks
Register-save mistakes, missing CFI, or stack misalignment can corrupt caller state and are hard to diagnose outside target hardware or emulation. PIC/shared-library paths and errno branches must match the surrounding sysdep macros for static and shared builds. Saved register offsets are shared across C headers and assembly; changing one side without the other breaks unwinding or context resume.

## Test/Build Signals
Assemble and link the `riscv64` libc objects in both static and shared configurations; smoke tests should execute the exported symbol under qemu or target hardware. Runtime tests should cover nested calls, nonzero longjmp values, signal masks when applicable, and callee-saved/FPU register preservation.
