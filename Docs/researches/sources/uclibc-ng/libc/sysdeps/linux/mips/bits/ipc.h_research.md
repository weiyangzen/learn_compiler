# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/bits/ipc.h

## Purpose

This header maps mips System V IPC structures and constants into uClibc's public bits layer.

## Important APIs and Data Structures

Macros: `IPC_CREAT`, `IPC_EXCL`, `IPC_NOWAIT`, `IPC_RMID`, `IPC_SET`, `IPC_STAT`, `IPC_INFO`, `IPC_PRIVATE.; typedefs: none declared; structs: ipc_perm`.; function declarations: none declared

## Control Flow

There is no executable flow. Feature macros and kernel type definitions determine visible IPC record layouts and command values.

## Dependencies

It depends on Linux IPC UAPI structures, `<bits/kernel_types.h>`, `and public headers such as <sys/ipc.h>`, `<sys/msg.h>`, `<sys/sem.h>`, `or <sys/shm.h>`.

## Integration Points

It integrates SysV IPC libc APIs with kernel-compatible data structures.

## Risks

Field width, padding, and time type mismatches break binary compatibility with the kernel and can corrupt IPC metadata.

## Test/Build Signals

Build signals are IPC header compile tests. Runtime signals are msg/sem/shm create, stat, control, and removal operations.
