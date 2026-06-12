# Research: sources/uclibc-ng/include/sys/sem.h

## Purpose

`sources/uclibc-ng/include/sys/sem.h` declares `struct sembuf` and semaphore control/operation functions. In this subset it should be read as part of the System V semaphore API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_SEM_H 1`
- `#define __need_size_t`

Important type declarations include:
- `struct sembuf`

Exported or inline callable declarations include:
- `extern int semctl (int __semid, int __semnum, int __cmd, ...) __THROW;`
- `extern int semget (key_t __key, int __nsems, int __semflg) __THROW;`
- `extern int semop (int __semid, struct sembuf *__sops, size_t __nsops) __THROW;`
- `extern int semtimedop (int __semid, struct sembuf *__sops, size_t __nsops, const struct timespec *__timeout) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_SEM_H`, `__need_size_t)`, `preventing duplicate declarations in large include graphs. Feature-test branches such as __USE_GNU` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <stddef.h>`, `#include <sys/ipc.h>`, `#include <bits/sem.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

IPC users include it with `sys/ipc.h` for semaphore arrays.

## Risks

Variadic `semctl` arguments and union expectations are portability hazards.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/sem.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
