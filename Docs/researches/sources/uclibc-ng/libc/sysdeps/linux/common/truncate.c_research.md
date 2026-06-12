# Research: sources/uclibc-ng/libc/sysdeps/linux/common/truncate.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/truncate.c` provides the uClibc Linux implementation for truncate libc interface, centered on `truncate`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue, large-file/word-size handling.

## Important APIs and Data Structures

Functions defined here include `truncate`.

Private syscall wrappers include `truncate`.

Kernel syscall selectors referenced here include `__NR_truncate64`, `__NR_truncate`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Offset arguments are split into high/low words, with an extra dummy word on architectures that require 64-bit syscall alignment.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `unistd.h`, `endian.h`, `stdint.h`.

It depends on Linux syscall availability/signatures for `__NR_truncate64`, `__NR_truncate`.

## Integration Points

The object integrates into libc as the common Linux implementation for `truncate`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden libc annotations allow other libc objects to call the symbol without going through interposition paths.

## Risks

Large-file and 64-bit time/offset handling is sensitive to word size, argument ordering, and kernel syscall variants; mistakes can silently corrupt offsets or timestamps on 32-bit targets.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `truncate` success and errno failure paths.
