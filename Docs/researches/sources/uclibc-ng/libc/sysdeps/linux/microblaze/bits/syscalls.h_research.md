# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/bits/syscalls.h

## Purpose

This header defines inline/internal microblaze syscall macros for C sources that need direct Linux syscall access without an out-of-line wrapper.

## Important APIs and Data Structures

Macros: `_BITS_SYSCALLS_H`, `INTERNAL_SYSCALL_NCS`, `INTERNAL_SYSCALL_ERROR_P`, `LOAD_ARGS_0`, `ASM_ARGS_0`, `LOAD_ARGS_1`, `ASM_ARGS_1`, `LOAD_ARGS_2`, `ASM_ARGS_2`, `LOAD_ARGS_3`, `ASM_ARGS_3`, `LOAD_ARGS_4`, `ASM_ARGS_4`, `LOAD_ARGS_5`, `ASM_ARGS_5`, `LOAD_ARGS_6`, `ASM_ARGS_6`, `__SYSCALL_CLOBBERS`.; typedefs: none declared; structs: none declared; function declarations: none declared

## Control Flow

Callers expand `INTERNAL_SYSCALL*` or related macros; the expansion binds arguments to architecture-prescribed registers, emits the syscall trap/instruction, returns the raw result, and lets `INTERNAL_SYSCALL_ERROR_P` classify errno values.

## Dependencies

It depends on `<sys/syscall.h> include ordering`, `<errno.h>`, Linux syscall numbers, and compiler support for fixed-register inline assembly.

## Integration Points

It integrates generic uClibc syscall macro users with the microblaze kernel ABI and must agree with assembly `sysdep.h` wrappers.

## Risks

Argument register order, clobber lists, and error predicates are fragile. Missing `memory` or condition-code clobbers can let the compiler reorder unsafe memory operations around syscalls.

## Test/Build Signals

Build signals are compilation of C syscall users with zero through six arguments. Runtime signals are syscall smoke tests covering argument order and errno classification.
