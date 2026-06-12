# Research: sources/uclibc-ng/include/sys/shm.h

## Purpose

`sources/uclibc-ng/include/sys/shm.h` declares shared memory control, attach, detach, and allocation functions. In this subset it should be read as part of the System V shared memory API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_SHM_H 1`
- `#define __need_size_t`
- `#define __need_time_t`

Important type declarations include:
- `typedef __pid_t pid_t;`

Exported or inline callable declarations include:
- `extern int shmctl (int __shmid, int __cmd, struct shmid_ds *__buf) __THROW;`
- `extern int shmget (key_t __key, size_t __size, int __shmflg) __THROW;`
- `extern void *shmat (int __shmid, const void *__shmaddr, int __shmflg) __THROW;`
- `extern int shmdt (const void *__shmaddr) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_SHM_H`, `__need_size_t`, `__need_time_t)`, `preventing duplicate declarations in large include graphs. Feature-test branches such as __USE_XOPEN` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <stddef.h>`, `#include <sys/ipc.h>`, `#include <bits/shm.h>`, `#include <time.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

It uses `sys/ipc.h` and `bits/shm.h` to expose kernel-compatible shared memory descriptors.

## Risks

Pointer attach addresses, size types, and permission structures are ABI-sensitive.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/shm.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
