# Research: sources/uclibc-ng/libc/sysdeps/linux/common/wait3.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/wait3.c` provides the uClibc Linux implementation for child process wait APIs, centered on `wait3`. It keeps the public libc entry point close to the Linux ABI while routing through the Linux sysdeps build rules.

## Important APIs and Data Structures

Functions defined here include `wait3`.

Data declarations cover structs `rusage`.

## Control Flow

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `sys/wait.h`.

## Integration Points

The object integrates into libc as the common Linux implementation for `wait3`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `wait3` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
