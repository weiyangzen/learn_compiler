# Research: sources/uclibc-ng/include/sys/swap.h

## Purpose

`sources/uclibc-ng/include/sys/swap.h` defines swap priority flags and declares `swapon`/`swapoff`. In this subset it should be read as part of the swap management API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_SWAP_H 1`
- `#define SWAP_FLAG_PREFER 0x8000 /* Set if swap priority is specified. */`
- `#define SWAP_FLAG_PRIO_MASK 0x7fff`
- `#define SWAP_FLAG_PRIO_SHIFT 0`

Exported or inline callable declarations include:
- `extern int swapon (const char *__path, int __flags) __THROW;`
- `extern int swapoff (const char *__path) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_SWAP_H`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`.

## Integration Points

System administration tools use it to control swap devices/files.

## Risks

Operations are privileged and Linux-specific; priority flag encoding must match the kernel.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/swap.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; keep runtime tests isolated because behavior may be privileged or kernel-specific.
