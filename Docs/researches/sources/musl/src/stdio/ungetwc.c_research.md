# Research: sources/musl/src/stdio/ungetwc.c

## Purpose

pushes one wide character back onto an input stream using multibyte conversion state.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `ungetwc()`.

## Control Flow

The function follows normal stdio wrapper flow: acquire the stream lock when needed, inspect or update FILE state, delegate to shared get/put/format/scan helpers, and release the lock before returning the public result.

## Dependencies

Included headers: `"stdio_impl.h"`, `"locale_impl.h"`, `<wchar.h>`, `<limits.h>`, `<ctype.h>`, `<string.h>`.

Runtime/library helpers referenced include: `memcpy`.

Behavior depends on stdio or internal locking.

## Integration Points

Symbols such as `ungetwc` integrate this file with musl FILE internals, public stdio entry points, formatter/scanner cores, and process-exit flushing paths.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- FILE flags and buffer pointers have tightly coupled invariants; changing one path can break mixed read/write streams, locking, or exit-time flushing.

## Test/Build Signals

- Build signal: `sources/musl/src/stdio/ungetwc.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: stdio tests cover buffered/unbuffered I/O, EOF/error flags, locking, format/scan edge cases, memory streams, pipes, temporary files, and mixed read/write transitions.
