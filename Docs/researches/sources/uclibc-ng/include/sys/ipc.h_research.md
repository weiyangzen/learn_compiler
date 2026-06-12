# Research: sources/uclibc-ng/include/sys/ipc.h

## Purpose

`sources/uclibc-ng/include/sys/ipc.h` defines common IPC typedefs and declares `ftok`. In this subset it should be read as part of the System V IPC base API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_IPC_H 1`

Important type declarations include:
- `typedef __uid_t uid_t;`
- `typedef __gid_t gid_t;`
- `typedef __mode_t mode_t;`
- `typedef __key_t key_t;`

Exported or inline callable declarations include:
- `extern key_t ftok (const char *__pathname, int __proj_id) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_IPC_H`), preventing duplicate declarations in large include graphs. Feature-test branches such as `__USE_XOPEN` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <bits/ipc.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

Message queues, semaphores, and shared memory headers include it for shared key and permission types.

## Risks

IPC key generation and permission layouts must match System V expectations and kernel structures.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/ipc.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
