# Research: sources/uclibc-ng/libc/sysdeps/linux/common/posix_fallocate.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/posix_fallocate.c` provides the uClibc Linux implementation for POSIX advisory/allocation helpers, centered on `posix_fallocate`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue, large-file/word-size handling, ABI symbol aliasing.

## Important APIs and Data Structures

Functions defined here include `posix_fallocate`.

Symbol aliases include `strong_alias(posix_fallocate,posix_fallocate64)`.

Kernel syscall selectors referenced here include `__NR_fallocate`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Alias macros bind internal implementation names to public ABI names and, where needed, hidden libc definitions.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `fcntl.h`, `bits/kernel-features.h`, `stdint.h`, `errno.h`.

It depends on Linux syscall availability/signatures for `__NR_fallocate`.

## Integration Points

The object integrates into libc as the common Linux implementation for `posix_fallocate`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden and weak/strong aliases connect internal names to exported symbols without duplicating implementation code.

## Risks

Large-file and 64-bit time/offset handling is sensitive to word size, argument ordering, and kernel syscall variants; mistakes can silently corrupt offsets or timestamps on 32-bit targets.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `posix_fallocate` success and errno failure paths.
