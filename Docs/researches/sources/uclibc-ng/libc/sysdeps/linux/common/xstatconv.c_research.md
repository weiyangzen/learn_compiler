# Research: sources/uclibc-ng/libc/sysdeps/linux/common/xstatconv.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/xstatconv.c` converts kernel stat layouts into libc stat/stat64 variants for older xstat-style compatibility entry points.

## Important APIs and Data Structures

Functions defined here include `__xstat_conv`, `__xstat32_conv`, `__xstat64_conv`.

Data declarations cover structs `stat`, `kernel_stat`, `kernel_stat64`, `stat64`.

## Control Flow

The function body is a small linear wrapper: validate or massage arguments if needed, invoke the kernel/libc primitive, and return its result using uClibc errno conventions.

## Dependencies

Includes used by this file are `sys/stat.h`, `string.h`, `xstatconv.h`.

## Integration Points

The object integrates into libc as the common Linux implementation for `__xstat_conv`, `__xstat32_conv`, `__xstat64_conv`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

Large-file and 64-bit time/offset handling is sensitive to word size, argument ordering, and kernel syscall variants; mistakes can silently corrupt offsets or timestamps on 32-bit targets.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `xstatconv` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
