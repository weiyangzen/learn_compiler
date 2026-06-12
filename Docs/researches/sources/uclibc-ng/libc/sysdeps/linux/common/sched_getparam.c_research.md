# Research: sources/uclibc-ng/libc/sysdeps/linux/common/sched_getparam.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/sched_getparam.c` provides the uClibc Linux implementation for `sched_getparam` and its configured public aliases. It keeps the libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Functions defined here include `_syscall2`.

Private syscall wrappers include `__syscall_sched_getparam`.

Data declarations cover structs `sched_param`.

Kernel syscall selectors referenced here include `__NR___syscall_sched_getparam`, `__NR_sched_getparam`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

## Dependencies

Includes used by this file are `sched.h`, `sys/types.h`, `sys/syscall.h`.

It depends on Linux syscall availability/signatures for `__NR___syscall_sched_getparam`, `__NR_sched_getparam`.

## Integration Points

The object integrates into libc as the common Linux implementation for `sched_getparam`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `sched_getparam` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
