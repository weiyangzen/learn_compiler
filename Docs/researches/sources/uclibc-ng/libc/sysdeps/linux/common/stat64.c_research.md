# Research: sources/uclibc-ng/libc/sysdeps/linux/common/stat64.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/stat64.c provides the uClibc Linux implementation for file metadata retrieval`, `centered on stat64`, `_syscall2`. It keeps the public libc entry point close to the Linux ABI while routing through kernel syscall glue.

## Important APIs and Data Structures

Functions defined here include `stat64`, `_syscall2`.

Private syscall wrappers include `__syscall_stat64`.

Data declarations cover structs `stat64`, `statx`, `kernel_stat64`.

Kernel syscall selectors referenced here include `__NR_fstatat64`, `__NR_stat64`, `__NR_statx`, `__NR___syscall_stat64`.

## Control Flow

Compilation first tests for the relevant `__NR_*` syscall number, defines a private `_syscallN` wrapper, and routes the libc function directly to that kernel entry.

When statx is enabled, the implementation fills a kernel `struct statx` and copies device, inode, time, size, and block fields into the libc stat layout.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `_lfs_64.h`, `sys/syscall.h`, `sys/stat.h`, `fcntl.h`, `unistd.h`, `statx_cp.h`, `xstatconv.h`.

It depends on Linux syscall availability/signatures for `__NR_fstatat64`, `__NR_stat64`, `__NR_statx`, `__NR___syscall_stat64`.

## Integration Points

The object integrates into libc as the common Linux implementation for `stat64`, `_syscall2`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden libc annotations allow other libc objects to call the symbol without going through interposition paths.

## Risks

Large-file and 64-bit time/offset handling is sensitive to word size, argument ordering, and kernel syscall variants; mistakes can silently corrupt offsets or timestamps on 32-bit targets.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `stat64` success and errno failure paths.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.
