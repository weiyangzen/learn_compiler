# Research: sources/uclibc-ng/include/sys/xattr.h

## Purpose

`sources/uclibc-ng/include/sys/xattr.h` declares get/list/set/remove xattr functions for path, symlink, and file-descriptor targets. In this subset it should be read as part of the extended attribute API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_XATTR_H 1`
- `#define XATTR_CREATE XATTR_CREATE`
- `#define XATTR_REPLACE XATTR_REPLACE`

Important type declarations include:
- `enum`

Exported or inline callable declarations include:
- `extern int setxattr (const char *__path, const char *__name, const void *__value, size_t __size, int __flags) __THROW;`
- `extern int lsetxattr (const char *__path, const char *__name, const void *__value, size_t __size, int __flags) __THROW;`
- `extern int fsetxattr (int __fd, const char *__name, const void *__value, size_t __size, int __flags) __THROW;`
- `extern ssize_t getxattr (const char *__path, const char *__name, void *__value, size_t __size) __THROW;`
- `extern ssize_t lgetxattr (const char *__path, const char *__name, void *__value, size_t __size) __THROW;`
- `extern ssize_t fgetxattr (int __fd, const char *__name, void *__value, size_t __size) __THROW;`
- `extern ssize_t listxattr (const char *__path, char *__list, size_t __size) __THROW;`
- `extern ssize_t llistxattr (const char *__path, char *__list, size_t __size) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_XATTR_H`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <sys/types.h>`.

## Integration Points

Filesystem tools and security-label consumers include it to reach libc wrappers over Linux xattr syscalls. It depends on `sys/types.h` for `ssize_t` and size-related types.

## Risks

The main risks are signed size return handling, const correctness of value buffers, and feature exposure of Linux-specific constants such as `XATTR_CREATE` and `XATTR_REPLACE`.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/xattr.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
