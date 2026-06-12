# Research: sources/uclibc-ng/libc/sysdeps/linux/common/statfs.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/statfs.c` provides the uClibc Linux implementation for file metadata retrieval, centered on `__libc_statfs`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue, ABI symbol aliasing.

## Important APIs and Data Structures

Functions defined here include `__libc_statfs`.

Private syscall wrappers include `__libc_statfs`.

Symbol aliases include `weak_alias(__libc_statfs,statfs)`.

Data declarations cover structs `statfs`.

Kernel syscall selectors referenced here include `__NR_statfs64`, `__NR_statfs`, `__NR___libc_statfs`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Alias macros bind internal implementation names to public ABI names and, where needed, hidden libc definitions.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `string.h`, `sys/param.h`, `sys/vfs.h`.

It depends on Linux syscall availability/signatures for `__NR_statfs64`, `__NR_statfs`, `__NR___libc_statfs`.

## Integration Points

The object integrates into libc as the common Linux implementation for `__libc_statfs`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden and weak/strong aliases connect internal names to exported symbols without duplicating implementation code.

Hidden libc annotations allow other libc objects to call the symbol without going through interposition paths.

## Risks

Large-file and 64-bit time/offset handling is sensitive to word size, argument ordering, and kernel syscall variants; mistakes can silently corrupt offsets or timestamps on 32-bit targets.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `statfs` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
