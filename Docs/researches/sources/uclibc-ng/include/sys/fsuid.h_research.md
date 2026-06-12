# Research: sources/uclibc-ng/include/sys/fsuid.h

## Purpose

`sources/uclibc-ng/include/sys/fsuid.h` declares Linux `setfsuid` and `setfsgid` helpers. In this subset it should be read as part of the filesystem uid/gid API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_FSUID_H 1`

Exported or inline callable declarations include:
- `extern int setfsuid (__uid_t __uid) __THROW;`
- `extern int setfsgid (__gid_t __gid) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_FSUID_H`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <sys/types.h>`.

## Integration Points

Privilege-sensitive filesystem code uses it to alter credentials used for path permission checks.

## Risks

These are Linux-specific and security-sensitive; wrong typedefs or availability assumptions can affect privilege handling.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/fsuid.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
