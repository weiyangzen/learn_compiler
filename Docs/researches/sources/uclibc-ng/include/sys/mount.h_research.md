# Research: sources/uclibc-ng/include/sys/mount.h

## Purpose

`sources/uclibc-ng/include/sys/mount.h defines mount flags and declares mount`, `umount`, `and umount2`. In this subset it should be read as part of the mount control API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_MOUNT_H 1`
- `#define BLOCK_SIZE 1024`
- `#define BLOCK_SIZE_BITS 10`
- `#define MS_RDONLY MS_RDONLY`
- `#define MS_NOSUID MS_NOSUID`
- `#define MS_NODEV MS_NODEV`
- `#define MS_NOEXEC MS_NOEXEC`
- `#define MS_SYNCHRONOUS MS_SYNCHRONOUS`

Important type declarations include:
- `enum`
- `enum`

Exported or inline callable declarations include:
- `extern int mount (const char *__special_file, const char *__dir, const char *__fstype, unsigned long int __rwflag, const void *__data) __THROW;`
- `extern int umount (const char *__special_file) __THROW;`
- `extern int umount2 (const char *__special_file, int __flags) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_MOUNT_H`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <sys/ioctl.h>`.

## Integration Points

Mount utilities use it to invoke filesystem mount/umount syscalls.

## Risks

Flags are Linux-specific ABI values and many operations require privilege; stale constants can cause dangerous mount behavior.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/mount.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; keep runtime tests isolated because behavior may be privileged or kernel-specific.
