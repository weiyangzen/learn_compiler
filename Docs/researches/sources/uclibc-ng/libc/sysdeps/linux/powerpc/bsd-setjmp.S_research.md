# Research: sources/uclibc-ng/libc/sysdeps/linux/powerpc/bsd-setjmp.S

## Purpose
Implements or describes the architecture setjmp/longjmp buffer ABI, saving and restoring callee-saved registers, stack state, return address, and optional floating-point state. This file is a powerpc setjmp component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: None visible in this file. Direct includes: `ppc_asm.h`. Callable symbols or assembly labels: `__setjmp`.

## Control Flow
Setjmp paths store callee-saved machine state into the jmp buffer; longjmp paths reload that state, normalize a zero return value to one where required, and branch back through the saved return address.

## Dependencies
This file depends on direct includes listed above. Within the restricted source set, the closest peer dependencies are files from the same `powerpc` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Coupled to `<setjmp.h>`, jmp buffer size/offset headers, unwinder assumptions, signal mask variants, and compiler ABI callee-save rules.

## Risks
PowerPC risks are dominated by register-save offsets, condition register and link register handling, endianness variants, kernel syscall conventions, and FPU/e500 feature conditionals. This file also participates in public ABI, so layout or constant changes can break already-built binaries or external tooling.

## Test/Build Signals
Build an powerpc uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run setjmp/longjmp tests covering nonzero and zero longjmp values plus floating-point preservation when the configured ABI supports it.
