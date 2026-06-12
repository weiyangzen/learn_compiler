# Research: sources/uclibc-ng/libc/sysdeps/linux/common/sched_get_priority_max.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/sched_get_priority_max.c` provides the uClibc Linux implementation for scheduler policy and CPU affinity, centered on `sched_get_priority_max`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Private syscall wrappers include `sched_get_priority_max`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

## Dependencies

Includes used by this file are `sys/syscall.h`, `sched.h`.

## Integration Points

The object integrates into libc as the common Linux implementation for `sched_get_priority_max`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `sched_get_priority_max` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
