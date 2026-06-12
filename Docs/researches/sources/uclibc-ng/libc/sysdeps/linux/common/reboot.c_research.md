# Research: sources/uclibc-ng/libc/sysdeps/linux/common/reboot.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/reboot.c` provides the uClibc Linux implementation for `reboot` and its configured public aliases. It keeps the libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Functions defined here include `_syscall3`.

Private syscall wrappers include `_reboot`.

Kernel syscall selectors referenced here include `__NR__reboot`, `__NR_reboot`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

## Dependencies

Includes used by this file are `sys/syscall.h`, `sys/reboot.h`.

It depends on Linux syscall availability/signatures for `__NR__reboot`, `__NR_reboot`.

## Integration Points

The object integrates into libc as the common Linux implementation for `reboot`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

Privilege-sensitive syscalls rely on kernel permission checks; libc must not add argument rewriting that changes security semantics.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `reboot` success and errno failure paths.
