# Research: sources/uclibc-ng/include/sys/stat.h

## Purpose

`sources/uclibc-ng/include/sys/stat.h` declares `stat` structures, file type/mode macros, ownership and timestamp types, and filesystem metadata operations. In this subset it should be read as part of the file metadata and mode APIs surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_STAT_H 1`
- `#define __S_ISTYPE(mode, mask) (((mode) & __S_IFMT) == (mask))`
- `#define S_ISDIR(mode) __S_ISTYPE((mode), __S_IFDIR)`
- `#define S_ISCHR(mode) __S_ISTYPE((mode), __S_IFCHR)`
- `#define S_ISBLK(mode) __S_ISTYPE((mode), __S_IFBLK)`
- `#define S_ISREG(mode) __S_ISTYPE((mode), __S_IFREG)`
- `#define S_ISUID __S_ISUID /* Set user ID on execution. */`
- `#define S_ISGID __S_ISGID /* Set group ID on execution. */`

Important type declarations include:
- `typedef __dev_t dev_t;`
- `typedef __gid_t gid_t;`
- `typedef __ino_t ino_t;`
- `typedef __ino64_t ino_t;`
- `typedef __mode_t mode_t;`
- `typedef __nlink_t nlink_t;`
- `typedef __off_t off_t;`
- `typedef __off64_t off_t;`

Exported or inline callable declarations include:
- `extern int stat (const char *__restrict __file, struct stat *__restrict __buf) __THROW __nonnull ((1, 2));`
- `extern int fstat (int __fd, struct stat *__buf) __THROW __nonnull ((2));`
- `extern int __REDIRECT_NTH (stat, (const char *__restrict __file, struct stat *__restrict __buf), stat64) __nonnull ((1, 2));`
- `extern int __REDIRECT_NTH (fstat, (int __fd, struct stat *__buf), fstat64) __nonnull ((2));`
- `extern int stat64 (const char *__restrict __file, struct stat64 *__restrict __buf) __THROW __nonnull ((1, 2));`
- `extern int fstat64 (int __fd, struct stat64 *__buf) __THROW __nonnull ((2));`
- `extern int fstatat (int __fd, const char *__restrict __file, struct stat *__restrict __buf, int __flag) __THROW __nonnull ((2, 3));`
- `extern int __REDIRECT_NTH (fstatat, (int __fd, const char *__restrict __file, struct stat *__restrict __buf, int __flag), fstatat64) __nonnull ((2, 3));`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_STAT_H`, `__S_ISTYPE)`, `preventing duplicate declarations in large include graphs. Feature-test branches such as __USE_GNU`, `__USE_BSD`, `__USE_MISC`, `__USE_XOPEN`, `__USE_LARGEFILE64`, `__USE_POSIX` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <bits/types.h> /* For __mode_t and __dev_t. */`, `#include <bits/stat.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

It is consumed by almost all filesystem-aware programs and by libc implementations that wrap `stat`, `fstat`, `lstat`, `mkdir`, `mknod`, `chmod`, `and related syscalls. It relies on architecture-specific bits/stat.h` layouts.

## Risks

This is highly ABI-sensitive: structure layout, 64-bit inode/off_t variants, time fields, and feature-test guards must match kernel and libc expectations. Macro changes can also alter common permission and file-type checks.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/stat.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
