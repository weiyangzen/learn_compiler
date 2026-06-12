# Research: sources/uclibc-ng/libc/misc/statfs/statfs64.c

## Purpose

`statfs64.c` implements `statfs64`, returning filesystem statistics for a pathname in a 64-bit `struct statfs64` buffer.

## Important APIs and Data Structures

Important APIs and data structures are `statfs64(const char *file, struct statfs64 *buf)`, fallback `struct statfs`, external `__libc_statfs`, and direct `INLINE_SYSCALL(statfs64, 3, file, sizeof(*buf), buf)`.

## Control Flow

If `__NR_statfs64` is unavailable, the function calls `__libc_statfs`, snapshots the 32-bit `struct statfs`, and copies fields into the 64-bit structure. If the syscall exists, it calls the kernel directly with the structure size.

## Dependencies

It depends on `_lfs_64.h`, `<sys/statfs.h>`, `<sys/syscall.h>`, `INLINE_SYSCALL`, `memcpy`, `and conditional fields _STATFS_F_FRSIZE and _STATFS_F_FLAGS`.

## Integration Points

This file integrates Linux-specific large-file statfs support and feeds `statvfs64.c` when Linux-specific syscalls are enabled.

## Risks

The fallback copy path can miss fields if `struct statfs` evolves or differs across architectures. The direct syscall path depends on the exact kernel ABI expecting a size argument.

## Test/Build Signals

Build signals are target coverage with and without `__NR_statfs64`. Tests should compare results against `statfs` for `/` or a temporary directory and check invalid path failures.
