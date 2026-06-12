# Research: sources/uclibc-ng/include/sys/syscall.h

## Purpose

`sources/uclibc-ng/include/sys/syscall.h` includes architecture syscall number definitions from `bits/sysnum.h`. In this subset it should be read as part of the syscall number wrapper surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYSCALL_H 1`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYSCALL_H`), preventing duplicate declarations in large include graphs. There is no runtime control flow in this file; its effect is through preprocessing and type/name visibility.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <bits/sysnum.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

Low-level code uses it for `SYS_*`/`__NR_*` constants used with raw syscall helpers.

## Risks

Numbers are architecture-specific; using wrong bits headers breaks every raw syscall callsite.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/syscall.h>` under the target uClibc-ng configuration; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout; keep runtime tests isolated because behavior may be privileged or kernel-specific.
