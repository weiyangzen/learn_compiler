# Research: sources/uclibc-ng/include/sys/sysctl.h

## Purpose

`sources/uclibc-ng/include/sys/sysctl.h` exposes Linux sysctl names and the obsolete sysctl declaration surface when enabled. In this subset it should be read as part of the legacy sysctl API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_SYSCTL_H 1`
- `#define __need_size_t`

Exported or inline callable declarations include:
- `extern int sysctl (int *__name, int __nlen, void *__oldval, size_t *__oldlenp, void *__newval, size_t __newlen) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_SYSCTL_H`, `__need_size_t`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <stddef.h>`, `#include <linux/sysctl.h>. Use of linux/...` headers ties the exposed constants or structs to kernel UAPI headers.

## Integration Points

Legacy system-tuning tools include it for old binary sysctl interfaces.

## Risks

The Linux sysctl syscall is obsolete; kernel header drift and disabled implementations are common.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/sysctl.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
