# Research: sources/uclibc-ng/include/sys/msg.h

## Purpose

`sources/uclibc-ng/include/sys/msg.h declares message queue structures and msgctl`, `msgget`, `msgrcv`, `msgsnd`. In this subset it should be read as part of the System V message queue API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_MSG_H`
- `#define __need_size_t`
- `#define __need_time_t`

Important type declarations include:
- `typedef __pid_t pid_t;`
- `typedef __ssize_t ssize_t;`
- `struct msgbuf`

Exported or inline callable declarations include:
- `extern int msgctl (int __msqid, int __cmd, struct msqid_ds *__buf) __THROW;`
- `extern int msgget (key_t __key, int __msgflg) __THROW;`
- `extern ssize_t msgrcv (int __msqid, void *__msgp, size_t __msgsz, long int __msgtyp, int __msgflg);`
- `extern int msgsnd (int __msqid, const void *__msgp, size_t __msgsz, int __msgflg);`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_MSG_H`, `__need_size_t`, `__need_time_t)`, `preventing duplicate declarations in large include graphs. Feature-test branches such as __USE_GNU` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <stddef.h>`, `#include <sys/ipc.h>`, `#include <bits/msq.h>`, `#include <time.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

It builds on `sys/ipc.h` and `bits/msq.h` for kernel-compatible queue metadata.

## Risks

Message sizes, signed returns, and structure layouts are ABI-sensitive.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/msg.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
