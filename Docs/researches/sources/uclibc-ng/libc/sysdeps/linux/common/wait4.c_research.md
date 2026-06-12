# Research: sources/uclibc-ng/libc/sysdeps/linux/common/wait4.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/wait4.c` provides the uClibc Linux implementation for `wait4` and its configured public aliases. It keeps the libc entry point close to the Linux ABI while routing through kernel syscall glue, ABI symbol aliasing.

## Important APIs and Data Structures

Functions defined here include `_syscall4`, `__wait4_nocancel`.

Private syscall wrappers include `__syscall_wait4`.

Symbol aliases include `strong_alias(__wait4_nocancel,wait4)`.

Data declarations cover structs `rusage`, `timeval`.

Kernel syscall selectors referenced here include `__NR_wait4`, `__NR___syscall_wait4`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Alias macros bind internal implementation names to public ABI names and, where needed, hidden libc definitions.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `sys/wait.h`, `sys/resource.h`.

It depends on Linux syscall availability/signatures for `__NR_wait4`, `__NR___syscall_wait4`.

## Integration Points

The object integrates into libc as the common Linux implementation for `_syscall4`, `__wait4_nocancel`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden and weak/strong aliases connect internal names to exported symbols without duplicating implementation code.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `wait4` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
