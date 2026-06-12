# Research: sources/uclibc-ng/libc/misc/sysvipc/Makefile.in

## Purpose

`Makefile.in` declares the System V IPC source wrappers for keys, the legacy `ipc` multiplexer, semaphores, shared memory, and message queues.

## Important APIs and Data Structures

Important variables are `CSRC-y`, `which starts with ftok.c and __syscall_ipc.c`, `then adds wrapper translation units for sem.c`, `shm.c`, `and msgq.c; MISC_SYSVIPC_DIR; MISC_SYSVIPC_OUT; MISC_SYSVIPC_OBJ; libc-y; and objclean-y`.

## Control Flow

The build maps each wrapper file to an output object, appends all objects to libc, and defines a clean target for `*.o` and `*.os` artifacts.

## Dependencies

It depends on top-level make rules and on the multi-source pattern where wrappers define `L_* macros and include sem.c`, `shm.c`, `or msgq.c`.

## Integration Points

This file is the build integration point that exposes SysV IPC ABI functions even though most logic lives in shared implementation files.

## Risks

Missing one wrapper from `CSRC-y` removes that public IPC symbol from libc. Including a shared implementation directly would either emit no API or too many APIs depending on macro state.

## Test/Build Signals

Build signals are object files for every semaphore, shared-memory, and message-queue wrapper plus `ftok.o` and `__syscall_ipc.o`.
