# Research: sources/musl/src/ipc/semctl.c

## Purpose

Implements the System V IPC public entry point `semctl` as a thin musl wrapper over direct per-operation syscalls or the legacy multiplexed `SYS_ipc` ABI.

## Important APIs/Data Structures

Functions and aliases: `semctl`.

Data structures: `union semun`, `struct semid_ds`.

Kernel/syscall identifiers: `SYS_ipc`, `SYS_semctl`, `IPCOP_semctl`.

## Control Flow

The wrapper normalizes the command/arguments, optionally applies IPC time64 or broken-mode compatibility adjustments, dispatches the syscall, then maps the raw result through `__syscall_ret`.

## Dependencies

Direct includes: `<sys/sem.h>`, `<stdarg.h>`, `<endian.h>`, `"syscall.h"`, `"ipc.h"`.

Kernel boundary: `SYS_ipc`, `SYS_semctl`, `IPCOP_semctl`.

## Integration Points

Integrated by `<sys/msg.h>`, `<sys/sem.h>`, or `<sys/shm.h>` public calls. The wrappers share `ipc.h` so command-number masking, `SYS_ipc` multiplexing, and time64 high/low field conversion remain consistent across SysV IPC families.

## Risks

ABI drift risk: syscall numbers, argument order, structure layout, and time64 compatibility must match the target architecture exactly. Legacy `SYS_ipc` multiplexing has architecture-specific calling conventions and mode/time field quirks.

## Test/Build Signals

Build signal: compile with the target architecture syscall headers so the referenced `SYS_*` and structure layouts are available. Runtime signal: syscall wrapper tests should cover success, kernel `ENOSYS`/`EINVAL` style failures, errno mapping, and any fallback branch present in the source. Specific signal: include 32-bit/time64 build coverage.
