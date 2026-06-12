# Research: sources/musl/src/stdio/fmemopen.c

## Purpose

implements memory-backed FILE streams with custom read/write/seek/close callbacks.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `mseek()`, `mread()`, `mwrite()`, `mclose()`.

Data structures declared or defined here include: `struct cookie`, `struct mem_FILE`.

## Control Flow

The implementation manipulates FILE internals directly: it locks when required, checks mode/flag state, moves read/write buffer pointers, calls stream callbacks or syscalls, and records EOF/error state. Allocation-backed streams also grow or release buffers on close/finalization.

## Dependencies

Included headers: `"stdio_impl.h"`, `<errno.h>`, `<string.h>`, `<stdlib.h>`, `<stddef.h>`, `<inttypes.h>`, `"libc.h"`.

Runtime/library helpers referenced include: `close`, `read`, `write`, `malloc`, `memcpy`, `memset`, `strchr`.

Behavior depends on errno/error propagation.

## Integration Points

Symbols such as `mseek`, `mread`, `mwrite`, `mclose` integrate this file with musl FILE internals, public stdio entry points, formatter/scanner cores, and process-exit flushing paths.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- FILE flags and buffer pointers have tightly coupled invariants; changing one path can break mixed read/write streams, locking, or exit-time flushing.

## Test/Build Signals

- Build signal: `sources/musl/src/stdio/fmemopen.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: stdio tests cover buffered/unbuffered I/O, EOF/error flags, locking, format/scan edge cases, memory streams, pipes, temporary files, and mixed read/write transitions.
