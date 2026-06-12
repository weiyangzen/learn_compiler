# Research: sources/valgrind/memcheck/tests/x86-linux/shm.c

## Purpose
This file tests Memcheck scalar handling for System V shared-memory syscalls on x86 Linux while allowing the syscalls to succeed.

## Important APIs and Data Structures
It uses raw syscalls `__NR_shmget`, `__NR_shmat`, `__NR_shmctl`, and `__NR_shmdt`; SysV constants such as `IPC_PRIVATE`, `IPC_CREAT`, `IPC_EXCL`, `IPC_INFO`, and `IPC_RMID`; and `struct shmid_ds`. `VALGRIND_MAKE_MEM_NOACCESS` makes the `shmid_ds` buffer inaccessible before the `shmctl` call.

## Control Flow
`main` creates undefined zero `x0`, creates a private shared-memory segment, attaches it, calls `shmctl` with an inaccessible buffer, detaches the segment, and finally removes it. Each observed syscall is bracketed by `GO`, `SY`, and `SUCC`.

## Dependencies
The file depends on `scalar.h`, `../../memcheck.h`, SysV IPC headers, and kernel support for shared memory.

## Integration Points
It supplements the scalar syscall family with syscalls whose useful Memcheck behavior requires successful resource allocation and cleanup. Its output follows the same `GO` format as the scalar harness.

## Risks
System IPC availability, permissions, namespace limits, or cleanup failure can cause environmental flakiness. The `shmctl` buffer is deliberately made no-access, so wrapper behavior changes can alter expected diagnostics.

## Test/Build Signals
A passing run creates, attaches, detaches, and removes a segment without assertions. Expected stderr contains scalar labels for `shmget`, `shmat`, `shmctl`, and `shmdt`.
