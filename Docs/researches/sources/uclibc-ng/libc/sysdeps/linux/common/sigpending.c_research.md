# Research: sources/uclibc-ng/libc/sysdeps/linux/common/sigpending.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/sigpending.c` provides the uClibc Linux implementation for `sigpending` and its configured public aliases. It keeps the libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Functions defined here include `_syscall2`.

Private syscall wrappers include `__rt_sigpending`, `sigpending`.

Kernel syscall selectors referenced here include `__NR_rt_sigpending`, `__NR___rt_sigpending`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `signal.h`.

It depends on Linux syscall availability/signatures for `__NR_rt_sigpending`, `__NR___rt_sigpending`.

## Integration Points

The object integrates into libc as the common Linux implementation for `sigpending`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `sigpending` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
