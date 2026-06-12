# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv64/sys/user.h

## Purpose
This header defines `riscv64` debugger/procfs register views used by ELF core notes and ptrace-facing tools. It aligns libc-visible structures with kernel register and floating-point save areas.

## Important APIs/Data Structures
- No exported declarations are present; the file is a placeholder or build marker that documents implementation location.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: None found in this file. External coupling: public libc headers that include this private architecture header.

## Integration Points
Included by public `<sys/...>` headers and by tools or libc code that needs procfs, ucontext, user-register, or I/O declarations for this architecture.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly.

## Test/Build Signals
Compile a minimal `riscv64` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear.
