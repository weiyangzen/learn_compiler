# Research: sources/uclibc-ng/libc/sysdeps/linux/common/umount2.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/umount2.c` provides the uClibc Linux implementation for mount namespace operations, centered on `umount2`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue, ABI symbol aliasing.

## Important APIs and Data Structures

Private syscall wrappers include `umount2`, `umount`.

Symbol aliases include `strong_alias(umount,umount2)`.

Kernel syscall selectors referenced here include `__NR_umount2`, `__NR_oldumount`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Alias macros bind internal implementation names to public ABI names and, where needed, hidden libc definitions.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `sys/mount.h`.

It depends on Linux syscall availability/signatures for `__NR_umount2`, `__NR_oldumount`.

## Integration Points

The object integrates into libc as the common Linux implementation for `umount2`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden and weak/strong aliases connect internal names to exported symbols without duplicating implementation code.

Hidden libc annotations allow other libc objects to call the symbol without going through interposition paths.

## Risks

Privilege-sensitive syscalls rely on kernel permission checks; libc must not add argument rewriting that changes security semantics.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `umount2` success and errno failure paths.
