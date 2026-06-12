# Research: sources/uclibc-ng/libc/sysdeps/linux/kvx/bits/stat.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/kvx/bits/stat.h` defines public `struct stat` and `struct stat64` layouts plus file-type/mode constants for this architecture. The file has 145 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Important preprocessor definitions include `_STAT_VER_LINUX_OLD`, `_STAT_VER_KERNEL`, `_STAT_VER_SVR4`, `_STAT_VER_LINUX`, `_STAT_VER`, `_MKNOD_VER_LINUX`, `_MKNOD_VER_SVR4`, `_MKNOD_VER`, `_STATBUF_ST_BLKSIZE`, `_STATBUF_ST_RDEV`, `_STATBUF_ST_NSEC`, `__S_IFMT`, `__S_IFDIR`, `__S_IFCHR`, `__S_IFBLK`, `__S_IFREG`, `__S_IFIFO`, `__S_IFLNK. Important data structures and typedefs include struct stat`, `struct timespec st_atim; /* Time of last access. */`, `struct timespec st_mtim; /* Time of last modification. */`, `struct timespec st_ctim; /* Time of last status change. */`, `struct stat64`, `struct timespec st_atim; /* Time of last access. */`, `struct timespec st_mtim; /* Time of last modification. */`, `struct timespec st_ctim; /* Time of last status change. */. The file directly includes or imports #include <bits/align64bit.h>`, `#include <bits/wordsize.h>`, `#include <endian.h>`.

## Control Flow

There is no executable runtime path in this header. Control flow is compile-time: include guards prevent duplicate definitions, feature-test macros expose selected declarations, and downstream C or assembly code consumes the constants and layouts.

## Dependencies

Direct dependencies are `#include <bits/align64bit.h>`, `#include <bits/wordsize.h>`, `#include <endian.h>. It also depends on the kvx Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of kvx` register names and calling conventions.

## Integration Points

The header is reached through generic libc public headers such as `<fcntl.h>`, `<sys/stat.h>`, `<setjmp.h>`, `<bits/syscalls.h>`, `or related uClibc internals when the configured target architecture is kvx`.

## Risks

Header constants and structure padding are ABI commitments; mismatches can break binary compatibility or confuse kernel-facing tools.

## Test and Build Signals

Build signal: configure uClibc for `kvx` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Header signals include preprocessing/compiling small translation units that include the public header and static assertions for structure sizes, offsets, and constant values where ABI tests exist.
