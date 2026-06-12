# Research: sources/uclibc-ng/libc/sysdeps/linux/common/readahead.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/readahead.c` provides the uClibc Linux implementation for byte-stream input, centered on `readahead`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue, large-file/word-size handling.

## Important APIs and Data Structures

Functions defined here include `readahead`.

Private syscall wrappers include `readahead`.

Kernel syscall selectors referenced here include `__NR_readahead`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

Offset arguments are split into high/low words, with an extra dummy word on architectures that require 64-bit syscall alignment.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `fcntl.h`, `bits/wordsize.h`.

It depends on Linux syscall availability/signatures for `__NR_readahead`.

## Integration Points

The object integrates into libc as the common Linux implementation for `readahead`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `readahead` success and errno failure paths.
