# Research: sources/musl/src/stdio/fgetln.c

## Purpose

Implements the public stdio `fgetln` entry point by coordinating FILE state, buffering, locking, and shared formatter/scanner helpers.

## Important APIs/Data Structures

Important macros/constants in this file include: `_GNU_SOURCE`.

## Control Flow

The function follows normal stdio wrapper flow: acquire the stream lock when needed, inspect or update FILE state, delegate to shared get/put/format/scan helpers, and release the lock before returning the public result.

## Dependencies

Included headers: `"stdio_impl.h"`, `<string.h>`.

Behavior depends on stdio or internal locking.

## Integration Points

This file integrates with musl FILE internals, public stdio entry points, formatter/scanner cores, and process-exit flushing paths.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- FILE flags and buffer pointers have tightly coupled invariants; changing one path can break mixed read/write streams, locking, or exit-time flushing.

## Test/Build Signals

- Build signal: `sources/musl/src/stdio/fgetln.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: stdio tests cover buffered/unbuffered I/O, EOF/error flags, locking, format/scan edge cases, memory streams, pipes, temporary files, and mixed read/write transitions.
