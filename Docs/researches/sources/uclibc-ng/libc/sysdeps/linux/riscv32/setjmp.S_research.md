# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv32/setjmp.S

## Purpose
Implements or describes the architecture setjmp/longjmp buffer ABI, saving and restoring callee-saved registers, stack state, return address, and optional floating-point state. The setjmp entry records callee-saved registers and optional floating-point state before returning zero to the direct caller.

## Important APIs/Data Structures
Detected preprocessor definitions: None visible in this file. Direct includes: `sysdep.h`, `sys/asm.h. Callable symbols or assembly labels: _setjmp`, `setjmp`, `__sigsetjmp. Visibility/alias annotations: _setjmp`, `__GI__setjmp`.

## Control Flow
Setjmp paths store callee-saved machine state into the jmp buffer; longjmp paths reload that state, normalize a zero return value to one where required, and branch back through the saved return address.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros. Within the restricted source set, the closest peer dependencies are files from the same `riscv32` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Coupled to `<setjmp.h>`, jmp buffer size/offset headers, unwinder assumptions, signal mask variants, and compiler ABI callee-save rules.

## Risks
RISC-V 32-bit risks include ILP32 register sizing, stack alignment, syscall argument register mapping, floating-point ABI variants, and time64 or kernel ABI compatibility. This file also participates in public ABI, so layout or constant changes can break already-built binaries or external tooling.

## Test/Build Signals
Build an riscv32 uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run setjmp/longjmp tests covering nonzero and zero longjmp values plus floating-point preservation when the configured ABI supports it.
