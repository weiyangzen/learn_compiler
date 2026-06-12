# Research: sources/uclibc-ng/libc/sysdeps/linux/frv/lstat64.c

## Purpose
Provides frv stat-family compatibility glue between Linux kernel stat layouts and public libc stat structures. The source is 18 lines / 482 bytes and belongs to the FR-V Linux/uClibc-ng architecture port with FDPIC support hooks subset requested for group_007339.

## Important APIs/Data Structures
- Syscall wrapper macros: `int, lstat64, const char *, file_name, struct stat64 *, buf`.
- Types and layouts: `stat64`.
- Hidden libc exports: `lstat64`.

## Control Flow
The wrapper issues the relevant stat-family syscall, receives an architecture kernel_stat buffer, and converts fields into the public stat or stat64 layout before returning to libc callers.

## Dependencies
- Includes: `<_lfs_64.h>`, `<sys/syscall.h>`, `<sys/stat.h>`.
- Depends on the frv Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..

## Integration Points
- Compiled into the architecture-specific libc object set and reached through standard libc symbols or internal low-level hooks.
- Integrates with filesystem APIs and any compatibility conversion layer using kernel_stat structures.

## Risks
- Timestamp, inode, device, and padding conversions must match both old and 64-bit stat ABI variants.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng frv sysdeps build with the target cross toolchain.
- Runtime signal: compare stat/fstat/lstat and 64-bit variants on regular files, symlinks, large inode values, and timestamp fields.
