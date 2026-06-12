# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/bits/syscalls.h

## Purpose
Defines inline syscall machinery for NDS32, including constant syscall instructions and runtime-number fallback through `sys_syscall`.

## Important APIs/Data Structures
The important surface includes macros/constants `_BITS_SYSCALLS_H`, `X(x)`, `Y(x)`, `LIB_SYSCALL`, `__issue_syscall(syscall_name)`, `INTERNAL_SYSCALL_ERROR_P(val`, `err)`, `INTERNAL_SYSCALL_ERRNO(val`, `err)`, `INLINE_SYSCALL(name`, `nr`, `args...)`, `INTERNAL_SYSCALL_DECL(err)`, `INTERNAL_SYSCALL(name`, `err`, `nr`, `args...)`, `and 17 more; syscall references syscall`.

## Control Flow
`INTERNAL_SYSCALL` expands to `internal_syscallN` with a compile-time syscall immediate, while `INTERNAL_SYSCALL_NCS` uses `internal_syscall_ncsN` and the `LIB_SYSCALL` path for runtime syscall numbers. Arguments are bound to `$r0` through `$r5`, with the seventh argument temporarily pushed on the stack.

## Dependencies
direct includes `<errno.h>`, `<common/sysdep.h>; the nds32` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated through public libc headers that include architecture `<bits/...>` fragments; applications normally do not include it directly unless the guard permits it.

## Risks
NDS32 syscall immediates must be compile-time constants for the direct form. Register constraints, stack adjustment for seven arguments, and the `>= 0xfffff001u` error test are ABI-critical.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
