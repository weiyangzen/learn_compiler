# Research: sources/uclibc-ng/libc/sysdeps/linux/common/unshare.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/unshare.c` provides the uClibc Linux implementation for unshare libc interface, centered on `unshare`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Private syscall wrappers include `unshare`.

Kernel syscall selectors referenced here include `__NR_unshare`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `sched.h`.

It depends on Linux syscall availability/signatures for `__NR_unshare`.

## Integration Points

The object integrates into libc as the common Linux implementation for `unshare`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

Privilege-sensitive syscalls rely on kernel permission checks; libc must not add argument rewriting that changes security semantics.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `unshare` success and errno failure paths.
