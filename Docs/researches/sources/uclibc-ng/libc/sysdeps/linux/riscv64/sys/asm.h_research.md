# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv64/sys/asm.h

## Purpose
This file provides `riscv64` assembler convenience macros for symbol definitions, alignment, register-size loads/stores, and function boundaries used by nearby hand-written assembly.

## Important APIs/Data Structures
- Assembly entries/macros: `symbol`.
- Global symbols: `symbol`.
- Macros/constants: `_SYS_ASM_H`, `PTRLOG`, `SZREG`, `REG_S`, `REG_L`, `FREG_L`, `FREG_S`, `SZFREG`, `LEAF`, `END`, `ALMASK`.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: None found in this file. External coupling: public libc headers that include this private architecture header.

## Integration Points
Included by public `<sys/...>` headers and by tools or libc code that needs procfs, ucontext, user-register, or I/O declarations for this architecture.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `riscv64` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear.
