# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/bits/stat.h

## Purpose

This header defines mips ABI structures and constants for `stat.h` public interfaces.

## Important APIs and Data Structures

Macros: `_STAT_VER_LINUX_OLD`, `_STAT_VER_KERNEL`, `_STAT_VER_SVR4`, `_STAT_VER_LINUX`, `_STAT_VER`, `_MKNOD_VER_LINUX`, `_MKNOD_VER_SVR4`, `_MKNOD_VER`, `st_atime`, `st_mtime`, `st_ctime`, `_STATBUF_ST_BLKSIZE`, `_STATBUF_ST_RDEV`, `_STATBUF_ST_NSEC`, `__S_IFMT`, `__S_IFDIR`, `__S_IFCHR`, `__S_IFBLK; additional symbols are present in the file.; typedefs: none declared; structs: stat`, `timespec`, `stat64`.; function declarations: none declared

## Control Flow

There is no runtime flow. The header exposes structure layouts, ioctl/termios/resource constants, or filesystem-stat records selected by feature macros.

## Dependencies

It depends on Linux UAPI layout for this architecture and uClibc kernel type definitions.

## Integration Points

It integrates public libc APIs backed by `stat.h` with kernel-compatible binary layouts.

## Risks

The risk is ABI layout drift, especially padding and word-size dependent fields. Numeric constants must match kernel expectations exactly.

## Test/Build Signals

Build signals are public header compile tests and structure-size checks. Runtime signals are representative syscalls/ioctls using these structures.
