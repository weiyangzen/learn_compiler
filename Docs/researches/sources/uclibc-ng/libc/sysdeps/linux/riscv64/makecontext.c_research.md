# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv64/makecontext.c

## Purpose
This file implements or defines the `riscv64 System V context API. It saves`, `restores`, `or constructs ucontext_t machine state so getcontext`, `setcontext`, `swapcontext`, `and makecontext` interoperate with the register ABI.

## Important APIs/Data Structures
- Functions: `__makecontext`.
- Aliases/visibility: `__makecontext, makecontext`.

## Control Flow
`__makecontext` aligns the supplied stack, seeds saved PC/SP and callee-saved registers in `uc_mcontext`, places up to eight arguments into RISC-V argument registers, and spills remaining arguments onto the new stack.

## Dependencies
Direct includes: `sysdep.h`, `sys/asm.h`, `sys/ucontext.h`, `stdarg.h`, `assert.h`. External coupling: the architecture register ABI and exact saved-state offsets shared with assembly.

## Integration Points
Compiled or included as part of the architecture sysdeps layer and consumed by higher-level generic libc code through weak aliases, hidden definitions, or public header inclusion.

## Risks
Syscall wrappers depend on exact argument order, 64-bit alignment, and errno translation for the target ABI. Saved register offsets are shared across C headers and assembly; changing one side without the other breaks unwinding or context resume.

## Test/Build Signals
Cross-compile the `riscv64` object and run focused libc syscall/API tests under target hardware or qemu where available. Runtime tests should cover nested calls, nonzero longjmp values, signal masks when applicable, and callee-saved/FPU register preservation.
