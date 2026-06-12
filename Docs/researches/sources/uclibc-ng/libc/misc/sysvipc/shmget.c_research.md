# Research: sources/uclibc-ng/libc/misc/sysvipc/shmget.c

## Purpose

`shmget.c` selects the System V shared-memory `shmget` creation/lookup branch from the shared shared-memory implementation.

## Important APIs and Data Structures

The file defines `L_shmget` and includes `"shm.c"`. The selected public API is `shmget`; syscall logic and helper structures are in the included shared implementation.

## Control Flow

The preprocessor enables only `shmget`. At runtime the selected branch uses a direct shared-memory syscall when defined or the legacy IPC multiplexer fallback.

## Dependencies

It depends on the macro-selected branch in `"shm.c"`, `ipc.h`, and the relevant System V IPC public headers included by the shared implementation.

## Integration Points

This wrapper produces a single libc object for the selected System V IPC symbol listed in `libc/misc/sysvipc/Makefile.in`.

## Risks

The wrapper risk is branch-selection mismatch; architecture-specific ABI risks are described in `shm.c`.

## Test/Build Signals

Build signals are successful compilation of this wrapper and an object exporting `shmget` without unrelated IPC symbols from `"shm.c"`.
