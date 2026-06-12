# Research: sources/uclibc-ng/libc/sysdeps/linux/sh/bits/syscalls.h

## Purpose
This file is low-level `sh` syscall glue. It supplies inline assembly constraints, assembler entry macros, error translation, and calling-sequence helpers used by generated or hand-written syscall wrappers.

## Important APIs/Data Structures
- Macros/constants: `_BITS_SYSCALLS_H`, `__SH_SYSCALL_TRAP_BASE`, `SYSCALL_INST_STR`, `SYSCALL_INST_STR0`, `SYSCALL_INST_STR1`, `SYSCALL_INST_STR2`, `SYSCALL_INST_STR3`, `SYSCALL_INST_STR4`, `SYSCALL_INST_STR5`, `SYSCALL_INST_STR6`, `SYSCALL_INST_PAD`, `ASMFMT_0`, `ASMFMT_1`, `ASMFMT_2`, `ASMFMT_3`, `ASMFMT_4`, `ASMFMT_5`, `ASMFMT_6`, `ASMFMT_7`, `SUBSTITUTE_ARGS_0`, `SUBSTITUTE_ARGS_1`, `SUBSTITUTE_ARGS_2`, `SUBSTITUTE_ARGS_3`, `SUBSTITUTE_ARGS_4`, `SUBSTITUTE_ARGS_5`, `SUBSTITUTE_ARGS_6`, `SUBSTITUTE_ARGS_7`, `INTERNAL_SYSCALL_NCS`, and 1 more.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: `errno.h`. External coupling: Linux syscall numbers and the uClibc `INLINE_SYSCALL`/`PSEUDO` errno machinery, public libc headers that include this private architecture header.

## Integration Points
Included indirectly by standardized public headers such as `<sys/mman.h>`, `<sys/shm.h>`, `<fenv.h>`, `<setjmp.h>`, `or <sys/socket.h>` after feature-test macros have been applied.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `sh` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear.
