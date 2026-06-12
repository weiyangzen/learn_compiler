# Research: sources/uclibc-ng/libc/sysdeps/linux/common/ptrace.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/ptrace.c` provides the uClibc Linux implementation for `ptrace` and its configured public aliases. It keeps the libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Functions defined here include `_syscall4`.

Private syscall wrappers include `__syscall_ptrace`.

Data declarations cover enums `__ptrace_request`.

Kernel syscall selectors referenced here include `__NR_ptrace`, `__NR___syscall_ptrace`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Variadic mode arguments are read with `va_start`/`va_arg` before the syscall is issued, matching open-style ABI requirements.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `sys/types.h`, `sys/ptrace.h`, `stdarg.h`.

It depends on Linux syscall availability/signatures for `__NR_ptrace`, `__NR___syscall_ptrace`.

## Integration Points

The object integrates into libc as the common Linux implementation for `ptrace`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

Privilege-sensitive syscalls rely on kernel permission checks; libc must not add argument rewriting that changes security semantics.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `ptrace` success and errno failure paths.
