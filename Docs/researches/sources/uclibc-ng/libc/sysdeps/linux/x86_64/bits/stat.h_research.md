# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/bits/stat.h

## Purpose

`bits/stat.h` defines x86_64 public `stat` and `stat64` structures plus version constants for file-status wrappers.

## Important APIs and Data Structures

Visible declarations include macros `_STAT_VER_KERNEL`, `_STAT_VER_SVR4`, `_STAT_VER_LINUX`, `_MKNOD_VER_LINUX`, `_MKNOD_VER_SVR4`, `_MKNOD_VER`, `_STAT_VER`, `st_atime`, `st_mtime`, `st_ctime`, `_STATBUF_ST_BLKSIZE`, `_STATBUF_ST_RDEV`, `_STATBUF_ST_NSEC`, `__S_IFMT`, `__S_IFDIR`, `__S_IFCHR`, `__S_IFBLK`, `__S_IFREG`, `and 14 more`, `types or tagged layouts stat`, `timespec`, `stat64`, functions none detected, and assembly/public labels none detected. Direct include inputs are none detected.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the `struct stat`, `struct stat64`, `timestamp aliases`, `and version macros visible to libc internals or applications; notable gates are _SYS_STAT_H`, `__WORDSIZE == 32`, `__WORDSIZE == 64 || !defined __USE_FILE_OFFSET64`, `__WORDSIZE == 64`, `defined(__USE_MISC) || defined(__USE_XOPEN2K8)`, `__USE_FILE_OFFSET64`, `__USE_LARGEFILE64`, `__USE_ATFILE`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs none detected. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Public file metadata layout is ABI-sensitive. Time fields, padding, and large-file aliases must match both libc wrappers and application expectations.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
