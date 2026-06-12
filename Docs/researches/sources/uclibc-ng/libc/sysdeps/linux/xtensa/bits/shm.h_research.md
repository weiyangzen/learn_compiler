# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/shm.h

## Purpose

Defines Xtensa/Linux System V shared memory constants and structures.

## Important APIs/Data Structures

Provides permissions/flags such as `SHM_R`, `SHM_W`, `SHM_RDONLY`, `SHM_REMAP`, lock commands, `SHMLBA`, `struct shmid_ds`, `struct shminfo`, and `struct shm_info`.

## Control Flow

No runtime flow exists; definitions are consumed by `shmget`, `shmat`, and `shmctl` users.

## Dependencies

Depends on `<bits/types.h>`, `struct ipc_perm`, and Linux shared-memory ABI layout.

## Integration Points

Integrated with `<sys/shm.h>` and SysV IPC shared memory wrappers.

## Risks

ABI layout errors can corrupt ownership, size, and attach-count reporting.

## Test/Build Signals

Signals are shared-memory runtime tests creating, attaching, querying, locking, and removing segments.
