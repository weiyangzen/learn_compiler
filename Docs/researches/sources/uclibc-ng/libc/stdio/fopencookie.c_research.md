# Research: sources/uclibc-ng/libc/stdio/fopencookie.c

## Purpose
Implements GNU `fopencookie`, creating a `FILE` backed by caller-provided read/write/seek/close callbacks.

## Important APIs/Data Structures
`fopencookie(void *cookie, const char *mode, cookie_io_functions_t io_functions)` or bcc `_fopencookie` allocates `_IO_cookie_file_t`, initializes a `FILE`, calls `_stdio_fopen`, installs callbacks, and stores the cookie.

## Control Flow
It allocates a combined cookie file object, initializes ownership/buffer/lock fields, fakes an fdopen-compatible call to `_stdio_fopen`, then marks the stream as custom and copies callback pointers.

## Dependencies
Depends on GNU extensions, `_stdio.h`, custom stream support, malloc, and `_stdio_fopen`.

## Integration Points
Foundation for `fmemopen` and user-defined streams; `_stdio.h` read/write/seek/close macros dispatch through these callbacks.

## Risks
Custom stream fd sentinel and callback NULL handling must match `_stdio.h`; double-close and missing callbacks are compatibility-sensitive.

## Test/Build Signals
Tests should cover read-only, write-only, seekable, nonseekable, close callback, NULL callbacks, and error propagation through stdio I/O.
