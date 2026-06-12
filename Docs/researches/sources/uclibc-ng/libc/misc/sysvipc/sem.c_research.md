# Research: sources/uclibc-ng/libc/misc/sysvipc/sem.c

## Purpose

`sem.c is the shared implementation for System V semaphore APIs selected by L_semctl`, `L_semget`, `L_semop`, `and L_semtimedop` wrappers.

## Important APIs and Data Structures

Important APIs are `semctl`, `semget`, `semop`, `and semtimedop. Important data structures are local union semun`, `struct semid_ds`, `struct sembuf`, `struct timespec`, and time64 conversion helpers when enabled.

## Control Flow

`semctl` reads a varargs `union semun`, dispatches to direct `semctl` or `__syscall_ipc`, ORs commands with `__IPC_64`, and reconstructs time fields on 32-bit time64 configurations. `semget` and `semop` use direct syscalls when present or the multiplexer otherwise. `semtimedop` prefers the time64 syscall when configured, then direct `semtimedop`, then the multiplexer fallback.

## Dependencies

It depends on `<sys/sem.h>`, `<stdarg.h>`, `<stdlib.h>`, `ipc.h`, `syscall macros`, `and internal/time64_helpers.h for TO_TS64_P`.

## Integration Points

Wrapper files include this implementation to expose each semaphore symbol as a separate object. It integrates libc's semaphore ABI with direct and legacy Linux IPC syscall layouts.

## Risks

The varargs interface is fragile: callers must pass the expected `union semun` for commands that require it. ABI risks include `__IPC_64` command flagging, time64 conversion, and correct timeout pointer conversion.

## Test/Build Signals

Build signals are all four wrapper objects on targets with different syscall availability. Tests should cover semaphore creation, `IPC_STAT`, `SETVAL`, `GETVAL`, `semop`, timeout behavior, and 32-bit time64 structures.
