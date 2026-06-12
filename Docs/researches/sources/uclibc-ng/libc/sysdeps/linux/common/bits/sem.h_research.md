# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/sem.h

## Purpose
Defines common Linux/uClibc SysV semaphore ABI for use behind the public header guarded by `_SYS_SEM_H. In this subset it supplies semid_ds`, `sembuf`, `seminfo`, and semaphore command constants.

## Important APIs/Data Structures
Important extracted symbols include `semid_ds`, `ipc_perm`, `like`, `semun`, `seminfo`, `but`, `or`, `SEM_UNDO`, `GETPID`, `GETVAL`, `GETALL`, `GETNCNT`, `GETZCNT`, `SETVAL`, `SETALL`, `_SEM_SEMUN_UNDEFINED`, and 2 more.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`_SYS_SEM_H`, `defined(__UCLIBC_USE_TIME64__)`, `__USE_MISC`), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are `<sys/types.h>`, `<bits/wordsize.h>`. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

