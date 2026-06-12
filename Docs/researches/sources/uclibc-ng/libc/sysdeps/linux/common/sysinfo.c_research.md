# Research: sources/uclibc-ng/libc/sysdeps/linux/common/sysinfo.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/sysinfo.c` provides the uClibc Linux implementation for sysinfo libc interface, centered on `sysinfo`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Private syscall wrappers include `sysinfo`.

Data declarations cover structs `sysinfo`.

Kernel syscall selectors referenced here include `__NR_sysinfo`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `sys/sysinfo.h`.

It depends on Linux syscall availability/signatures for `__NR_sysinfo`.

## Integration Points

The object integrates into libc as the common Linux implementation for `sysinfo`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `sysinfo` success and errno failure paths.
