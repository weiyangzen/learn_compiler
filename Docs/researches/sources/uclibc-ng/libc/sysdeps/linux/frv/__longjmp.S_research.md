# Research: sources/uclibc-ng/libc/sysdeps/linux/frv/__longjmp.S

## Purpose
Defines or implements frv non-local jump context handling, including saved register layout and stack-unwind predicates for setjmp/longjmp. The source is 80 lines / 1630 bytes and belongs to the FR-V Linux/uClibc-ng architecture port with FDPIC support hooks subset requested for group_007339.

## Important APIs/Data Structures
- Assembly/exported symbols: `__longjmp`.
- Hidden libc exports: `__longjmp`.

## Control Flow
The setjmp side records callee-saved registers, stack pointer, return address, and optional signal-mask state. The longjmp side restores that register image and resumes execution with the requested nonzero return value.

## Dependencies
- Depends on the frv Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Assembly dependencies include register naming, syscall trap instruction encoding, ELF symbol visibility macros, and linker section placement..

## Integration Points
- Compiled into the architecture-specific libc object set and reached through standard libc symbols or internal low-level hooks.
- Integrates with libc setjmp/longjmp APIs, signal-mask variants, and unwinding checks.

## Risks
- Register save/restore mistakes, stack alignment errors, or wrong branch delay/return conventions can corrupt execution in ways that are hard to diagnose.
- The saved register set must match the public jmp_buf layout exactly; any mismatch breaks longjmp, cancellation, and stack-unwind decisions.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng frv sysdeps build with the target cross toolchain.
- Runtime signal: exercise setjmp, sigsetjmp, longjmp return values, callee-saved register preservation, and stack-unwind predicates.
