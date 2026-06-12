# Research: sources/uclibc-ng/libc/stdio/fmemopen.c

## Purpose
Implements GNU `fmemopen`, exposing a memory buffer as a stdio stream via custom stream callbacks.

## Important APIs/Data Structures
Defines `__fmo_cookie and callbacks fmo_read`, `fmo_write`, `fmo_seek`, `fmo_close; public fmemopen(void *s`, `size_t len`, `const char *modes) creates the cookie and delegates to fopencookie`.

## Control Flow
The public function allocates a cookie, optionally allocates a dynamic buffer, opens a cookie stream, initializes EOF/append position, and returns the stream. Callbacks copy bytes, enforce buffer bounds, maintain `pos`/`eof`, and free owned memory on close.

## Dependencies
Depends on GNU extensions, `_stdio.h`, `custom stream support`, `fopencookie`, malloc/free, and string/memory helpers.

## Integration Points
Builds memory streams on top of the custom stream subsystem and integrates with all normal stdio reads/writes through callbacks.

## Risks
Boundary semantics are risky: NUL termination on writes, append initial EOF discovery, EFBIG at full buffer, and seek restrictions differ from glibc notes.

## Test/Build Signals
Tests should cover fixed and allocated buffers, read/write/append modes, writes at capacity, seek within and beyond EOF, close cleanup, and NUL termination behavior.
