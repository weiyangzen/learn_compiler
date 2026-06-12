# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/ipc.h

## Purpose

Defines Xtensa/Linux System V IPC permission structure and common IPC constants.

## Important APIs/Data Structures

Provides `IPC_CREAT`, `IPC_EXCL`, `IPC_NOWAIT`, control commands, `IPC_PRIVATE`, and `struct ipc_perm` fields for key, uid/gid ownership, mode, sequence, and padding.

## Control Flow

No runtime flow exists; the header supplies ABI definitions used by msg/sem/shm wrappers.

## Dependencies

Depends on `<bits/types.h>` and Linux SysV IPC structure layout for Xtensa.

## Integration Points

Integrated with `<sys/ipc.h>` and message queue, semaphore, and shared memory APIs.

## Risks

Structure padding and field widths must match kernel expectations or `msgctl`/`shmctl` data will be misinterpreted.

## Test/Build Signals

Signals are ABI compile checks and SysV IPC runtime tests creating/querying/removing IPC objects.
