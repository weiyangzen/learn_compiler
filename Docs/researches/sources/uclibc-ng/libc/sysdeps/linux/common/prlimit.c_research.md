# Research: sources/uclibc-ng/libc/sysdeps/linux/common/prlimit.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/prlimit.c` provides the uClibc Linux implementation for resource-limit queries and updates, centered on `prlimit`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue, large-file/word-size handling.

## Important APIs and Data Structures

Functions defined here include `prlimit`.

Data declarations cover structs `rlimit`, `rlimit64; enums __rlimit_resource`.

Kernel syscall selectors referenced here include `__NR_prlimit64`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/resource.h`, `sysdep.h`, `stddef.h`.

It depends on Linux syscall availability/signatures for `__NR_prlimit64`.

## Integration Points

The object integrates into libc as the common Linux implementation for `prlimit`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `prlimit` success and errno failure paths.
