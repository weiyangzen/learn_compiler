# Research: sources/uclibc-ng/libc/sysdeps/linux/common/rename.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/rename.c` provides the uClibc Linux implementation for filesystem rename, centered on `rename`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Functions defined here include `rename`.

Private syscall wrappers include `renameat2`, `rename`.

Kernel syscall selectors referenced here include `__NR_renameat`, `__NR_rename`, `__NR_renameat2`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `stdio.h`, `unistd.h`, `fcntl.h`.

It depends on Linux syscall availability/signatures for `__NR_renameat`, `__NR_rename`, `__NR_renameat2`.

## Integration Points

The object integrates into libc as the common Linux implementation for `rename`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `rename` success and errno failure paths.
