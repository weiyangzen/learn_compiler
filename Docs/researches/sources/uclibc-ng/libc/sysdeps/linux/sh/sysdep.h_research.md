# Research: sources/uclibc-ng/libc/sysdeps/linux/sh/sysdep.h

## Purpose
This file is low-level `sh` syscall glue. It supplies inline assembly constraints, assembler entry macros, error translation, and calling-sequence helpers used by generated or hand-written syscall wrappers.

## Important APIs/Data Structures
- Assembly entries/macros: `name`, `_END`, `_NOERRNO`, `_END_NOERRNO`, `_ERRVAL`, `_END_ERRVAL`.
- Global symbols: `C_SYMBOL_NAME`.
- Macros/constants: `LOCAL`, `ALIGNARG`, `ASM_TYPE_DIRECTIVE`, `ASM_SIZE_DIRECTIVE`, `PLTJMP`, `ENTRY`, `END`, `syscall_error`, `mcount`, `SYS_ify`, `ret`, `MOVE`, `_IMM1`, `_IMM12`, `PSEUDO`, `PSEUDO_END`, `PSEUDO_NOERRNO`, `PSEUDO_END_NOERRNO`, `ret_NOERRNO`, `PSEUDO_ERRVAL`, `PSEUDO_END_ERRVAL`, `SYSCALL_ERROR_HANDLER`, `SYSCALL_ERROR_ERRNO`, `SYSCALL_INST_PAD`, `SYSCALL_INST0`, `SYSCALL_INST1`, `SYSCALL_INST2`, `SYSCALL_INST3`, and 4 more.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: `common/sysdep.h`, `features.h`, `libc/sysdeps/linux/sh/syscall_error.S. External coupling: Linux syscall numbers and the uClibc INLINE_SYSCALL/PSEUDO` errno machinery.

## Integration Points
Compiled or included as part of the architecture sysdeps layer and consumed by higher-level generic libc code through weak aliases, hidden definitions, or public header inclusion.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `sh` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear.
