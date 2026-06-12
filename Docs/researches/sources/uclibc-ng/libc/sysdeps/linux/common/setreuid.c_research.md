# Research: sources/uclibc-ng/libc/sysdeps/linux/common/setreuid.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/setreuid.c` provides the uClibc Linux implementation for `setreuid` and its configured public aliases. It keeps the libc entry point close to the Linux ABI while routing through kernel syscall glue, large-file/word-size handling.

## Important APIs and Data Structures

Functions defined here include `_syscall2`.

Private syscall wrappers include `setreuid`, `__syscall_setreuid`.

Kernel syscall selectors referenced here include `__NR_setreuid32`, `__NR_setreuid`, `__NR___syscall_setreuid`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `unistd.h`, `bits/wordsize.h`.

It depends on Linux syscall availability/signatures for `__NR_setreuid32`, `__NR_setreuid`, `__NR___syscall_setreuid`.

## Integration Points

The object integrates into libc as the common Linux implementation for `setreuid`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

Privilege-sensitive syscalls rely on kernel permission checks; libc must not add argument rewriting that changes security semantics.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `setreuid` success and errno failure paths.
