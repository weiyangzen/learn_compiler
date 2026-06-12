# Research: sources/uclibc-ng/libc/sysdeps/linux/common/sched_rr_get_interval.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/sched_rr_get_interval.c` provides the uClibc Linux implementation for `sched_rr_get_interval` and its configured public aliases. It keeps the libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Functions defined here include `_syscall2`.

Private syscall wrappers include `__syscall_sched_rr_get_interval`.

Data declarations cover structs `timespec`.

Kernel syscall selectors referenced here include `__NR_sched_rr_get_interval_time64`, `__NR___syscall_sched_rr_get_interval`, `__NR_sched_rr_get_interval`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sched.h`, `sys/types.h`, `sys/syscall.h`.

It depends on Linux syscall availability/signatures for `__NR_sched_rr_get_interval_time64`, `__NR___syscall_sched_rr_get_interval`, `__NR_sched_rr_get_interval`.

## Integration Points

The object integrates into libc as the common Linux implementation for `sched_rr_get_interval`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `sched_rr_get_interval` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
