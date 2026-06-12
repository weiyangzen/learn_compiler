# Research: sources/uclibc-ng/libc/sysdeps/linux/common/sched_getaffinity.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/sched_getaffinity.c` provides the uClibc Linux implementation for `sched_getaffinity` and its configured public aliases. It keeps the libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Functions defined here include `_syscall3`.

Private syscall wrappers include `__syscall_sched_getaffinity`.

Kernel syscall selectors referenced here include `__NR_sched_getaffinity`, `__NR___syscall_sched_getaffinity`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `sched.h`, `string.h`, `sys/types.h`, `sys/param.h`.

It depends on Linux syscall availability/signatures for `__NR_sched_getaffinity`, `__NR___syscall_sched_getaffinity`.

## Integration Points

The object integrates into libc as the common Linux implementation for `sched_getaffinity`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `sched_getaffinity` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
