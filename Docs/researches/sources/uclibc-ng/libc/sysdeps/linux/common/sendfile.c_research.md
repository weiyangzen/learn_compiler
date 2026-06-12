# Research: sources/uclibc-ng/libc/sysdeps/linux/common/sendfile.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/sendfile.c` provides the uClibc Linux implementation for in-kernel file transfer, centered on `sendfile`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue, large-file/word-size handling, ABI symbol aliasing.

## Important APIs and Data Structures

Functions defined here include `sendfile`.

Private syscall wrappers include `sendfile`.

Symbol aliases include `strong_alias_untyped(sendfile,sendfile64)`.

Kernel syscall selectors referenced here include `__NR_sendfile`, `__NR_sendfile64`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Alias macros bind internal implementation names to public ABI names and, where needed, hidden libc definitions.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `sys/sendfile.h`, `bits/wordsize.h`, `unistd.h`, `stddef.h`.

It depends on Linux syscall availability/signatures for `__NR_sendfile`, `__NR_sendfile64`.

## Integration Points

The object integrates into libc as the common Linux implementation for `sendfile`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden and weak/strong aliases connect internal names to exported symbols without duplicating implementation code.

Hidden libc annotations allow other libc objects to call the symbol without going through interposition paths.

## Risks

Large-file and 64-bit time/offset handling is sensitive to word size, argument ordering, and kernel syscall variants; mistakes can silently corrupt offsets or timestamps on 32-bit targets.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `sendfile` success and errno failure paths.
