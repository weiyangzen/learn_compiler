# Research: sources/musl/src/stdio/freopen.c

## Purpose

reopens an existing FILE object on a new path or mode while preserving stream identity.

## Important APIs/Data Structures

Kernel-facing API names referenced in the implementation include: `SYS_fcntl`.

## Control Flow

The implementation manipulates FILE internals directly: it locks when required, checks mode/flag state, moves read/write buffer pointers, calls stream callbacks or syscalls, and records EOF/error state. Allocation-backed streams also grow or release buffers on close/finalization.

## Dependencies

Included headers: `"stdio_impl.h"`, `<fcntl.h>`, `<unistd.h>`.

Runtime/library helpers referenced include: `syscall`, `__syscall`, `fcntl`, `open`, `close`, `read`, `write`.

Kernel ABI dependencies include: `SYS_fcntl`.

Behavior depends on stdio or internal locking.

## Integration Points

This file integrates with musl FILE internals, public stdio entry points, formatter/scanner cores, and process-exit flushing paths.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

- FILE flags and buffer pointers have tightly coupled invariants; changing one path can break mixed read/write streams, locking, or exit-time flushing.

## Test/Build Signals

- Build signal: `sources/musl/src/stdio/freopen.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: stdio tests cover buffered/unbuffered I/O, EOF/error flags, locking, format/scan edge cases, memory streams, pipes, temporary files, and mixed read/write transitions.
