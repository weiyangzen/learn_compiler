# Research: sources/uclibc-ng/libc/sysdeps/linux/common/pwritev.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/pwritev.c` provides the uClibc Linux implementation for byte-stream output, centered on `pwritev`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue, large-file/word-size handling.

## Important APIs and Data Structures

Functions defined here include `pwritev`.

Data declarations cover structs `iovec`.

Kernel syscall selectors referenced here include `__NR_pwritev`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/uio.h`, `sys/syscall.h`, `unistd.h`.

It depends on Linux syscall availability/signatures for `__NR_pwritev`.

## Integration Points

The object integrates into libc as the common Linux implementation for `pwritev`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

Large-file and 64-bit time/offset handling is sensitive to word size, argument ordering, and kernel syscall variants; mistakes can silently corrupt offsets or timestamps on 32-bit targets.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `pwritev` success and errno failure paths.
