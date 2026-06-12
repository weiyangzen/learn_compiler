# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/bits/syscalls.h

## Purpose

This header defines inline/internal mips syscall macros for C sources that need direct Linux syscall access without an out-of-line wrapper.

## Important APIs and Data Structures

Macros: `_BITS_SYSCALLS_H`, `INLINE_SYSCALL`, `INLINE_SYSCALL_NOERR_NCS`, `INTERNAL_SYSCALL_DECL`, `INTERNAL_SYSCALL_ERROR_P`, `INTERNAL_SYSCALL_ERRNO`, `INTERNAL_SYSCALL`, `INTERNAL_SYSCALL_NCS`, `ARG_TYPE`, `internal_syscall0`, `internal_syscall1`, `internal_syscall2`, `internal_syscall3`, `internal_syscall4`, `FORCE_FRAME_POINTER`, `internal_syscall5`, `internal_syscall6`, `internal_syscall7`; additional symbols are present in the file.; typedefs: none declared; structs: none declared; function declarations: none declared

## Control Flow

Callers expand `INTERNAL_SYSCALL*` or related macros; the expansion binds arguments to architecture-prescribed registers, emits the syscall trap/instruction, returns the raw result, and lets `INTERNAL_SYSCALL_ERROR_P` classify errno values.

## Dependencies

It depends on `<sys/syscall.h> include ordering`, `<errno.h>`, Linux syscall numbers, and compiler support for fixed-register inline assembly.

## Integration Points

It integrates generic uClibc syscall macro users with the mips kernel ABI and must agree with assembly `sysdep.h` wrappers.

## Risks

Argument register order, clobber lists, and error predicates are fragile. Missing `memory` or condition-code clobbers can let the compiler reorder unsafe memory operations around syscalls.

## Test/Build Signals

Build signals are compilation of C syscall users with zero through six arguments. Runtime signals are syscall smoke tests covering argument order and errno classification.
