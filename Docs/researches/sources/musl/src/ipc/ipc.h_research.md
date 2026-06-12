# Research: sources/musl/src/ipc/ipc.h

## Purpose

Defines System V IPC compatibility macros used by the message queue, semaphore, and shared-memory wrappers, including `SYS_ipc` operation numbers and time64 field fixups.

## Important APIs/Data Structures

Macros/constants: `IPCOP_semop`, `IPCOP_semget`, `IPCOP_semctl`, `IPCOP_semtimedop`, `IPCOP_msgsnd`, `IPCOP_msgrcv`, `IPCOP_msgget`, `IPCOP_msgctl`, `IPCOP_shmat`, `IPCOP_shmdt`, `IPCOP_shmget`, `IPCOP_shmctl`, `IPC_64`, `IPC_TIME64`, `IPC_CMD(cmd)`, `IPC_HILO(b,t)`.

Kernel/syscall identifiers: `IPCOP_semop`, `IPCOP_semget`, `IPCOP_semctl`, `IPCOP_semtimedop`, `IPCOP_msgsnd`, `IPCOP_msgrcv`, `IPCOP_msgget`, `IPCOP_msgctl`, `IPCOP_shmat`, `IPCOP_shmdt`, `IPCOP_shmget`, `IPCOP_shmctl`.

## Control Flow

The wrapper normalizes the command/arguments, optionally applies IPC time64 or broken-mode compatibility adjustments, dispatches the syscall, then maps the raw result through `__syscall_ret`.

## Dependencies

Direct includes: `"syscall.h"`.

Kernel boundary: `IPCOP_semop`, `IPCOP_semget`, `IPCOP_semctl`, `IPCOP_semtimedop`, `IPCOP_msgsnd`, `IPCOP_msgrcv`, `IPCOP_msgget`, `IPCOP_msgctl`, `IPCOP_shmat`, `IPCOP_shmdt`, `IPCOP_shmget`, `IPCOP_shmctl`.

## Integration Points

Integrated by `<sys/msg.h>`, `<sys/sem.h>`, or `<sys/shm.h>` public calls. The wrappers share `ipc.h` so command-number masking, `SYS_ipc` multiplexing, and time64 high/low field conversion remain consistent across SysV IPC families.

## Risks

ABI drift risk: syscall numbers, argument order, structure layout, and time64 compatibility must match the target architecture exactly.

## Test/Build Signals

Build signal: compile with the target architecture syscall headers so the referenced `SYS_*` and structure layouts are available. Runtime signal: syscall wrapper tests should cover success, kernel `ENOSYS`/`EINVAL` style failures, errno mapping, and any fallback branch present in the source. Specific signal: include 32-bit/time64 build coverage.
