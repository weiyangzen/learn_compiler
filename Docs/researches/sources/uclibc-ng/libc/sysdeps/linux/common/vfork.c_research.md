# Research: sources/uclibc-ng/libc/sysdeps/linux/common/vfork.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/vfork.c` provides the uClibc Linux implementation for vfork libc interface, centered on `__vfork`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue, ABI symbol aliasing.

## Important APIs and Data Structures

Functions defined here include `__vfork`.

Private syscall wrappers include `__vfork`.

Symbol aliases include `strong_alias(__vfork,vfork)`.

Kernel syscall selectors referenced here include `__NR_vfork`, `__NR_clone`, `__NR_fork`, `__NR___vfork`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Alias macros bind internal implementation names to public ABI names and, where needed, hidden libc definitions.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `unistd.h`, `signal.h`, `sys/types.h`.

It depends on Linux syscall availability/signatures for `__NR_vfork`, `__NR_clone`, `__NR_fork`, `__NR___vfork`.

## Integration Points

The object integrates into libc as the common Linux implementation for `__vfork`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden and weak/strong aliases connect internal names to exported symbols without duplicating implementation code.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `vfork` success and errno failure paths.
