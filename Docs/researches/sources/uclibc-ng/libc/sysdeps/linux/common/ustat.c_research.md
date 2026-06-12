# Research: sources/uclibc-ng/libc/sysdeps/linux/common/ustat.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/ustat.c` provides the uClibc Linux implementation for `ustat` and its configured public aliases. It keeps the libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Functions defined here include `_syscall2`.

Private syscall wrappers include `__syscall_ustat`.

Data declarations cover structs `ustat`.

Kernel syscall selectors referenced here include `__NR_ustat`, `__NR___syscall_ustat`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `sys/ustat.h`, `sys/sysmacros.h`.

It depends on Linux syscall availability/signatures for `__NR_ustat`, `__NR___syscall_ustat`.

## Integration Points

The object integrates into libc as the common Linux implementation for `ustat`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

Large-file and 64-bit time/offset handling is sensitive to word size, argument ordering, and kernel syscall variants; mistakes can silently corrupt offsets or timestamps on 32-bit targets.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `ustat` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
