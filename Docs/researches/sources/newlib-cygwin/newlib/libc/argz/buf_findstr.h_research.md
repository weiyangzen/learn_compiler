# Research: sources/newlib-cygwin/newlib/libc/argz/buf_findstr.h

## Purpose
This file declares the private bounded substring helper shared by argz_replace and envz lookup code.

## Important APIs/Data Structures
The exported API is int _buf_findstr(const char *str, char **buf, size_t *buf_len). The core data structure is an argz/envz buffer: a char array of adjacent NUL-terminated strings tracked by a size_t length.

## Control Flow
Has no runtime flow; it includes sys/types.h for size_t and exposes the scanner contract in a comment.

## Dependencies
It depends on the public argz.h/envz.h API where applicable, sys/types.h for size_t/error_t, string.h for byte/string operations, stdlib.h allocation routines, errno.h error codes, and the private buf_findstr helper where named.

## Integration Points
The argz files are compiled through libc/argz/Makefile.inc for non-ELIX level 1 builds and provide the NUL-separated vector substrate used directly by envz helpers.

## Risks
The header has no include guard, so duplicate inclusion relies on the single prototype being harmless.

## Test/Build Signals
Build signals are inclusion in libc_a_SOURCES through argz/Makefile.inc and successful libc archive compilation. Useful tests exercise empty vectors, allocation failure paths, boundary entries, and mutation of first, middle, and last entries.
