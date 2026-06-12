# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv64/setcontext.S

## Purpose
This file implements or defines the `riscv64 System V context API. It saves`, `restores`, `or constructs ucontext_t machine state so getcontext`, `setcontext`, `swapcontext`, `and makecontext` interoperate with the register ABI.

## Important APIs/Data Structures
- Assembly entries/macros: `__setcontext`, `_END`, `__start_context`.
- Aliases/visibility: `__setcontext, setcontext`.

## Control Flow
The assembly saves or restores integer and floating-point machine context through the offsets in `ucontext_t`, performs signal-mask syscalls where required, and resumes execution at the saved PC/SP. `swapcontext` combines a save of the outgoing state with a restore of the incoming state.

## Dependencies
Direct includes: `ucontext-macros.h`. External coupling: Linux syscall numbers and the uClibc `INLINE_SYSCALL`/`PSEUDO` errno machinery, the architecture register ABI and exact saved-state offsets shared with assembly.

## Integration Points
Exported into libc as an architecture implementation of a POSIX or Linux primitive and called directly by applications through the public libc symbol.

## Risks
Register-save mistakes, missing CFI, or stack misalignment can corrupt caller state and are hard to diagnose outside target hardware or emulation. PIC/shared-library paths and errno branches must match the surrounding sysdep macros for static and shared builds. Saved register offsets are shared across C headers and assembly; changing one side without the other breaks unwinding or context resume.

## Test/Build Signals
Assemble and link the `riscv64` libc objects in both static and shared configurations; smoke tests should execute the exported symbol under qemu or target hardware. Runtime tests should cover nested calls, nonzero longjmp values, signal masks when applicable, and callee-saved/FPU register preservation.
