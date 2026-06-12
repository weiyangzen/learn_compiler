# Research: sources/uclibc-ng/libc/sysdeps/linux/common/umount.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/umount.c` provides the uClibc Linux implementation for mount namespace operations, centered on `umount`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Functions defined here include `umount`.

Private syscall wrappers include `umount`, `umount2`.

Kernel syscall selectors referenced here include `__NR_umount`, `__NR_umount2`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `sys/mount.h`.

It depends on Linux syscall availability/signatures for `__NR_umount`, `__NR_umount2`.

## Integration Points

The object integrates into libc as the common Linux implementation for `umount`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

Privilege-sensitive syscalls rely on kernel permission checks; libc must not add argument rewriting that changes security semantics.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `umount` success and errno failure paths.
