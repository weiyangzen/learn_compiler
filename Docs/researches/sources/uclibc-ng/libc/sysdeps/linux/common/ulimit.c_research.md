# Research: sources/uclibc-ng/libc/sysdeps/linux/common/ulimit.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/ulimit.c` provides the uClibc Linux implementation for ulimit libc interface, centered on `ulimit`. It keeps the public libc entry point close to the Linux ABI while routing through the Linux sysdeps build rules.

## Important APIs and Data Structures

Functions defined here include `ulimit`.

Data declarations cover structs `rlimit`.

## Control Flow

Variadic mode arguments are read with `va_start`/`va_arg` before the syscall is issued, matching open-style ABI requirements.

## Dependencies

Includes used by this file are `sys/syscall.h`, `stdarg.h`, `unistd.h`, `ulimit.h`, `sys/resource.h`.

## Integration Points

The object integrates into libc as the common Linux implementation for `ulimit`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `ulimit` success and errno failure paths.
