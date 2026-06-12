# Research: sources/uclibc-ng/include/sys/kdaemon.h

## Purpose

`sources/uclibc-ng/include/sys/kdaemon.h` declares the legacy `bdflush` interface. In this subset it should be read as part of the legacy kernel daemon control surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_KDAEMON_H 1`

Exported or inline callable declarations include:
- `extern int bdflush (int __func, long int __data) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_KDAEMON_H`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`.

## Integration Points

Old system tools can call into the libc wrapper for kernel buffer flushing controls.

## Risks

The interface is obsolete and Linux-specific; modern kernels may not implement useful behavior.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/kdaemon.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
