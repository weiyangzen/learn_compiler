# Research: sources/uclibc-ng/libc/sysdeps/linux/sh/sys/ucontext.h

## Purpose
This file implements or defines the `sh System V context API. It saves`, `restores`, `or constructs ucontext_t machine state so getcontext`, `setcontext`, `swapcontext`, `and makecontext` interoperate with the register ABI.

## Important APIs/Data Structures
- Macros/constants: `_SYS_UCONTEXT_H`, `NGREG`, `R0`, `R1`, `R2`, `R3`, `R4`, `R5`, `R6`, `R7`, `R8`, `R9`, `R10`, `R11`, `R12`, `R13`, `R14`, `R15`, `NFPREG`.
- Typedefs: `greg_t`, `gregset_t`, `freg_t`, `fpregset_t`, `oldmask`, `uc_flags`.
- Structs: `ucontext`.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: `features.h`, `signal.h`, `bits/sigcontext.h`. External coupling: the architecture register ABI and exact saved-state offsets shared with assembly, public libc headers that include this private architecture header.

## Integration Points
Included by public `<sys/...>` headers and by tools or libc code that needs procfs, ucontext, user-register, or I/O declarations for this architecture.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `sh` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear. Layout-sensitive structs should be checked with sizeof/offsetof tests against kernel UAPI expectations or existing ABI baselines.
