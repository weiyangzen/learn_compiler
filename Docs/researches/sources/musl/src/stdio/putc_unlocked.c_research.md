# Research: sources/musl/src/stdio/putc_unlocked.c

## Purpose

Provides stdio support code for `putc_unlocked`, participating in FILE object state, buffering, or stream lifecycle management.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `fputc_unlocked()`, `_IO_putc_unlocked()`.

## Control Flow

The function follows normal stdio wrapper flow: acquire the stream lock when needed, inspect or update FILE state, delegate to shared get/put/format/scan helpers, and release the lock before returning the public result.

## Dependencies

Included headers: `"stdio_impl.h"`.

Behavior depends on weak aliases for public or compatibility symbols.

## Integration Points

Symbols such as `fputc_unlocked`, `_IO_putc_unlocked` integrate this file with musl FILE internals, public stdio entry points, formatter/scanner cores, and process-exit flushing paths.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- FILE flags and buffer pointers have tightly coupled invariants; changing one path can break mixed read/write streams, locking, or exit-time flushing.

## Test/Build Signals

- Build signal: `sources/musl/src/stdio/putc_unlocked.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: stdio tests cover buffered/unbuffered I/O, EOF/error flags, locking, format/scan edge cases, memory streams, pipes, temporary files, and mixed read/write transitions.
