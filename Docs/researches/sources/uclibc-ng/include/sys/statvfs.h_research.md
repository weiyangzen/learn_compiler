# Research: sources/uclibc-ng/include/sys/statvfs.h

## Purpose

`sources/uclibc-ng/include/sys/statvfs.h` declares `statvfs`/`fstatvfs` and filesystem block/inode count types. In this subset it should be read as part of the POSIX filesystem statvfs API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_STATVFS_H 1`

Important type declarations include:
- `typedef __fsblkcnt_t fsblkcnt_t; /* Type to count file system blocks. */`
- `typedef __fsfilcnt_t fsfilcnt_t; /* Type to count file system inodes. */`
- `typedef __fsblkcnt64_t fsblkcnt_t; /* Type to count file system blocks. */`
- `typedef __fsfilcnt64_t fsfilcnt_t; /* Type to count file system inodes. */`
- `struct statvfs *__restrict __buf)`
- `struct statvfs *__restrict __buf), statvfs64)`
- `struct statvfs64 *__restrict __buf)`

Exported or inline callable declarations include:
- `extern int statvfs (const char *__restrict __file, struct statvfs *__restrict __buf) __THROW __nonnull ((1, 2));`
- `extern int __REDIRECT_NTH (statvfs, (const char *__restrict __file, struct statvfs *__restrict __buf), statvfs64) __nonnull ((1, 2));`
- `extern int statvfs64 (const char *__restrict __file, struct statvfs64 *__restrict __buf) __THROW __nonnull ((1, 2));`
- `extern int fstatvfs (int __fildes, struct statvfs *__buf) __THROW __nonnull ((2));`
- `extern int __REDIRECT_NTH (fstatvfs, (int __fildes, struct statvfs *__buf), fstatvfs64) __nonnull ((2));`
- `extern int fstatvfs64 (int __fildes, struct statvfs64 *__buf) __THROW __nonnull ((2));`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_STATVFS_H`), preventing duplicate declarations in large include graphs. Feature-test branches such as `__USE_LARGEFILE64` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <bits/statvfs.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

Portable filesystem code uses it instead of Linux-specific `statfs`.

## Risks

Type widths and large-file variants must match feature-test and architecture settings.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/statvfs.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
