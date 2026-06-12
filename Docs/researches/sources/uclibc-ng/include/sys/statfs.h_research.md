# Research: sources/uclibc-ng/include/sys/statfs.h

## Purpose

`sources/uclibc-ng/include/sys/statfs.h` declares `statfs`/`fstatfs` and 64-bit variants around `struct statfs`. In this subset it should be read as part of the filesystem statfs API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_STATFS_H 1`

Exported or inline callable declarations include:
- `extern int statfs (const char *__file, struct statfs *__buf) __THROW __nonnull ((1, 2));`
- `extern int __REDIRECT_NTH (statfs, (const char *__file, struct statfs *__buf), statfs64) __nonnull ((1, 2));`
- `extern int statfs64 (const char *__file, struct statfs64 *__buf) __THROW __nonnull ((1, 2));`
- `extern int fstatfs (int __fildes, struct statfs *__buf) __THROW __nonnull ((2));`
- `extern int __REDIRECT_NTH (fstatfs, (int __fildes, struct statfs *__buf), fstatfs64) __nonnull ((2));`
- `extern int fstatfs64 (int __fildes, struct statfs64 *__buf) __THROW __nonnull ((2));`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_STATFS_H`), preventing duplicate declarations in large include graphs. Feature-test branches such as `__USE_LARGEFILE64` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <bits/statfs.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

Filesystem tools use it for block and capacity information through libc wrappers.

## Risks

Structure layout and 64-bit block counters are architecture-sensitive.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/statfs.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
