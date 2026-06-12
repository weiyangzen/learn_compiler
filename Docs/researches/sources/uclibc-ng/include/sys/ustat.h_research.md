# Research: sources/uclibc-ng/include/sys/ustat.h

## Purpose

`sources/uclibc-ng/include/sys/ustat.h` declares obsolete `ustat` around device filesystem statistics. In this subset it should be read as part of the legacy filesystem statistics API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_USTAT_H 1`

Exported or inline callable declarations include:
- `extern int ustat (__dev_t __dev, struct ustat *__ubuf) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_USTAT_H`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <sys/types.h>`, `#include <bits/ustat.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

Old filesystem tools may still include it, backed by `bits/ustat.h` layout.

## Risks

The syscall is obsolete and structure layout is legacy/architecture-specific.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/ustat.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
