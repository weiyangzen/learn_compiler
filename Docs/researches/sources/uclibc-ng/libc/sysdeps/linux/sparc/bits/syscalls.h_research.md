# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/bits/syscalls.h

## Purpose
This file is low-level `sparc` syscall glue. It supplies inline assembly constraints, assembler entry macros, error translation, and calling-sequence helpers used by generated or hand-written syscall wrappers.

## Important APIs/Data Structures
- Macros/constants: `_BITS_SYSCALLS_H`, `__SYSCALL_STRING`, `__SYSCALL_CLOBBERS`, `DEBUG_SYSCALL`, `INTERNAL_SYSCALL_NCS`, `INTERNAL_SYSCALL_ERROR_P`, `CALL_ERRNO_LOCATION`, `__CLONE_SYSCALL_STRING`, `INLINE_CLONE_SYSCALL`, `LOAD_ARGS_0`, `ASM_ARGS_0`, `LOAD_ARGS_1`, `ASM_ARGS_1`, `LOAD_ARGS_2`, `ASM_ARGS_2`, `LOAD_ARGS_3`, `ASM_ARGS_3`, `LOAD_ARGS_4`, `ASM_ARGS_4`, `LOAD_ARGS_5`, `ASM_ARGS_5`, `LOAD_ARGS_6`, `ASM_ARGS_6`.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: None found in this file. External coupling: Linux syscall numbers and the uClibc `INLINE_SYSCALL`/`PSEUDO` errno machinery, public libc headers that include this private architecture header.

## Integration Points
Included indirectly by standardized public headers such as `<sys/mman.h>`, `<sys/shm.h>`, `<fenv.h>`, `<setjmp.h>`, `or <sys/socket.h>` after feature-test macros have been applied.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `sparc` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear.
