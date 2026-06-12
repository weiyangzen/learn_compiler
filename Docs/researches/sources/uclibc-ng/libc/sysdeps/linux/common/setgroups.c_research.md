# Research: sources/uclibc-ng/libc/sysdeps/linux/common/setgroups.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/setgroups.c` provides the uClibc Linux implementation for `setgroups` and its configured public aliases. It keeps the libc entry point close to the Linux ABI while routing through kernel syscall glue, large-file/word-size handling.

## Important APIs and Data Structures

Functions defined here include `_syscall2`.

Private syscall wrappers include `setgroups`, `__syscall_setgroups`.

Kernel syscall selectors referenced here include `__NR_setgroups32`, `__NR_setgroups`, `__NR___syscall_setgroups`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `grp.h`, `errno.h`, `stdlib.h`, `unistd.h`, `sys/types.h`.

It depends on Linux syscall availability/signatures for `__NR_setgroups32`, `__NR_setgroups`, `__NR___syscall_setgroups`.

## Integration Points

The object integrates into libc as the common Linux implementation for `setgroups`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden libc annotations allow other libc objects to call the symbol without going through interposition paths.

## Risks

Privilege-sensitive syscalls rely on kernel permission checks; libc must not add argument rewriting that changes security semantics.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `setgroups` success and errno failure paths.
