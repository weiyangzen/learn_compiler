# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv64/__longjmp.S

## Purpose
Implements or describes the architecture setjmp/longjmp buffer ABI, saving and restoring callee-saved registers, stack state, return address, and optional floating-point state. The implementation restores only ABI-preserved state saved by the matching setjmp path; changing offsets requires updating jmpbuf offset headers and tests together.

## Important APIs/Data Structures
Detected preprocessor definitions: None visible in this file. Direct includes: `sysdep.h`, `sys/asm.h. Callable symbols or assembly labels: __longjmp. Visibility/alias annotations: __longjmp`.

## Control Flow
Setjmp paths store callee-saved machine state into the jmp buffer; longjmp paths reload that state, normalize a zero return value to one where required, and branch back through the saved return address.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros. Within the restricted source set, the closest peer dependencies are files from the same `riscv64` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Coupled to `<setjmp.h>`, jmp buffer size/offset headers, unwinder assumptions, signal mask variants, and compiler ABI callee-save rules.

## Risks
RISC-V 64-bit risks include LP64 register sizing, syscall error-range checks, atomic builtin availability, and keeping shared RISC-V headers synchronized with 64-bit ABI expectations. This file also participates in public ABI, so layout or constant changes can break already-built binaries or external tooling.

## Test/Build Signals
Build an riscv64 uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run setjmp/longjmp tests covering nonzero and zero longjmp values plus floating-point preservation when the configured ABI supports it.
