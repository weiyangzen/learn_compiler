# Research: sources/uclibc-ng/libc/sysdeps/linux/common/sched_cpucount.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/sched_cpucount.c` provides the uClibc Linux implementation for scheduler policy and CPU affinity, centered on `__sched_cpucount`. It keeps the public libc entry point close to the Linux ABI while routing through the Linux sysdeps build rules.

## Important APIs and Data Structures

Functions defined here include `__sched_cpucount`.

## Control Flow

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `limits.h`, `sched.h`.

## Integration Points

The object integrates into libc as the common Linux implementation for `__sched_cpucount`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `sched_cpucount` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
