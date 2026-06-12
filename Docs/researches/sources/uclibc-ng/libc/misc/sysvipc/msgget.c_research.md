# Research: sources/uclibc-ng/libc/misc/sysvipc/msgget.c

## Purpose

`msgget.c` selects the `msgget` message-queue creation/lookup branch from the shared message queue implementation.

## Important APIs and Data Structures

The file defines `L_msgget` and includes `"msgq.c"`. The selected public API is `msgget`; syscall logic and helper structures are in the included shared implementation.

## Control Flow

The preprocessor enables only the `msgget` branch. At runtime the selected code chooses a direct syscall when available or the legacy IPC multiplexer fallback.

## Dependencies

It depends on the macro-selected branch in `"msgq.c"`, `ipc.h`, and the relevant System V IPC public headers included by the shared implementation.

## Integration Points

This wrapper produces a single libc object for the selected System V IPC symbol listed in `libc/misc/sysvipc/Makefile.in`.

## Risks

The wrapper risk is selecting the wrong branch; runtime ABI risks are documented in `msgq.c`.

## Test/Build Signals

Build signals are successful compilation of this wrapper and an object exporting `msgget` without unrelated IPC symbols from `"msgq.c"`.
