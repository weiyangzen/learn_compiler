# Research: sources/uclibc-ng/libc/sysdeps/linux/common/stat.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/stat.c` provides the uClibc Linux implementation for file metadata retrieval, centered on `stat`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue, large-file/word-size handling, ABI symbol aliasing.

## Important APIs and Data Structures

Functions defined here include `stat`.

Symbol aliases include `strong_alias_untyped(stat,stat64)`.

Data declarations cover structs `stat`, `stat64`, `statx`, `kernel_stat64`, `kernel_stat`.

Kernel syscall selectors referenced here include `__NR_fstatat64`, `__NR_stat`, `__NR_newfstatat`, `__NR_statx`, `__NR_stat64`, `__NR_fstat64`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

When statx is enabled, the implementation fills a kernel `struct statx` and copies device, inode, time, size, and block fields into the libc stat layout.

Alias macros bind internal implementation names to public ABI names and, where needed, hidden libc definitions.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `sys/syscall.h`, `unistd.h`, `sys/stat.h`, `bits/uClibc_arch_features.h`, `fcntl.h`, `statx_cp.h`, `xstatconv.h`.

It depends on Linux syscall availability/signatures for `__NR_fstatat64`, `__NR_stat`, `__NR_newfstatat`, `__NR_statx`, `__NR_stat64`, `__NR_fstat64`.

## Integration Points

The object integrates into libc as the common Linux implementation for `stat`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden and weak/strong aliases connect internal names to exported symbols without duplicating implementation code.

Hidden libc annotations allow other libc objects to call the symbol without going through interposition paths.

## Risks

Large-file and 64-bit time/offset handling is sensitive to word size, argument ordering, and kernel syscall variants; mistakes can silently corrupt offsets or timestamps on 32-bit targets.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `stat` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
