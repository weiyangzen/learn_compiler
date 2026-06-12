# Research: sources/uclibc-ng/libc/sysdeps/linux/common/setpgid.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/setpgid.c` provides the uClibc Linux implementation for `setpgid` and its configured public aliases. It keeps the libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Functions defined here include `_syscall2`.

Private syscall wrappers include `__syscall_setpgid`.

Kernel syscall selectors referenced here include `__NR___syscall_setpgid`, `__NR_setpgid`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `unistd.h`.

It depends on Linux syscall availability/signatures for `__NR___syscall_setpgid`, `__NR_setpgid`.

## Integration Points

The object integrates into libc as the common Linux implementation for `setpgid`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden libc annotations allow other libc objects to call the symbol without going through interposition paths.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `setpgid` success and errno failure paths.
