# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv64/sysdep.h

## Purpose
This file is low-level `riscv64` syscall glue. It supplies inline assembly constraints, assembler entry macros, error translation, and calling-sequence helpers used by generated or hand-written syscall wrappers.

## Important APIs/Data Structures
- Assembly entries/macros: `name`, `_END`, `_NEORRNO`, `_NOERRNO`, `_END_NOERRNO`, `_ERRVAL`, `_END_ERRVAL`.
- Macros/constants: `_LINUX_RISCV_SYSDEP_H`, `ENTRY`, `L`, `PSEUDO`, `PSEUDO_END`, `SYSCALL_ERROR_HANDLER`, `PSEUDO_NOERRNO`, `PSEUDO_END_NOERRNO`, `ret_NOERRNO`, `PSEUDO_ERRVAL`, `PSEUDO_END_ERRVAL`, `ret_ERRVAL`, `SYS_ify`, `HAVE_CLOCK_GETRES_VSYSCALL`, `HAVE_CLOCK_GETTIME_VSYSCALL`, `HAVE_GETTIMEOFDAY_VSYSCALL`, `HAVE_GETCPU_VSYSCALL`.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: `common/sysdep.h`, `sys/syscall.h`, `sys/asm.h`, `errno.h. External coupling: Linux syscall numbers and the uClibc INLINE_SYSCALL/PSEUDO` errno machinery.

## Integration Points
Compiled or included as part of the architecture sysdeps layer and consumed by higher-level generic libc code through weak aliases, hidden definitions, or public header inclusion.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `riscv64` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear.
