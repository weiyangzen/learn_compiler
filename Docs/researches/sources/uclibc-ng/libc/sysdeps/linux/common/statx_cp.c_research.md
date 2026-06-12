# Research: sources/uclibc-ng/libc/sysdeps/linux/common/statx_cp.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/statx_cp.c` copies Linux `struct statx` fields into legacy `struct stat` and `struct stat64` layouts when statx is the selected backend.

## Important APIs and Data Structures

Functions defined here include `__cp_stat64_statx`, `__cp_stat_statx`.

Data declarations cover structs `stat64`, `statx`, `stat`.

Kernel syscall selectors referenced here include `__NR_fstat64`, `__NR_fstatat64`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

When statx is enabled, the implementation fills a kernel `struct statx` and copies device, inode, time, size, and block fields into the libc stat layout.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `bits/uClibc_arch_features.h`, `stddef.h`, `string.h`, `sys/stat.h`, `statx_cp.h`.

It depends on Linux syscall availability/signatures for `__NR_fstat64`, `__NR_fstatat64`.

## Integration Points

The object integrates into libc as the common Linux implementation for `__cp_stat64_statx`, `__cp_stat_statx`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

Large-file and 64-bit time/offset handling is sensitive to word size, argument ordering, and kernel syscall variants; mistakes can silently corrupt offsets or timestamps on 32-bit targets.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `statx_cp` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
