# Research: sources/uclibc-ng/libc/sysdeps/linux/sh/sys/user.h

## Purpose
This header defines `sh` debugger/procfs register views used by ELF core notes and ptrace-facing tools. It aligns libc-visible structures with kernel register and floating-point save areas.

## Important APIs/Data Structures
- Macros/constants: `_SYS_USER_H`, `NBPG`, `UPAGES`, `HOST_TEXT_START_ADDR`, `HOST_DATA_START_ADDR`, `HOST_STACK_END_ADDR`.
- Structs: `user_fpu_struct`, `user`, `pt_regs`, `regs`.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: `unistd.h`, `asm/ptrace.h`. External coupling: public libc headers that include this private architecture header.

## Integration Points
Included by public `<sys/...>` headers and by tools or libc code that needs procfs, ucontext, user-register, or I/O declarations for this architecture.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `sh` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear. Layout-sensitive structs should be checked with sizeof/offsetof tests against kernel UAPI expectations or existing ABI baselines.
