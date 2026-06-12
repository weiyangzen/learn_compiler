# Research: sources/newlib-cygwin/newlib/libc/argz/envz_get.c

## Purpose
This file returns the value portion for a named envz entry.

## Important APIs/Data Structures
The exported API is envz_get(const char *envz, size_t envz_len, const char *name). The core data structure is an argz/envz buffer: a char array of adjacent NUL-terminated strings tracked by a size_t length.

## Control Flow
Searches with _buf_findstr; if the match is followed by '=', returns the byte after it, and if followed by NUL treats it as a NULL entry.

## Dependencies
It depends on the public argz.h/envz.h API where applicable, sys/types.h for size_t/error_t, string.h for byte/string operations, stdlib.h allocation routines, errno.h error codes, and the private buf_findstr helper where named.

## Integration Points
The argz files are compiled through libc/argz/Makefile.inc for non-ELIX level 1 builds and provide the NUL-separated vector substrate used directly by envz helpers.

## Risks
It returns NULL both for a NULL envz entry and for no matching entry, so callers needing that distinction must call envz_entry.

## Test/Build Signals
Build signals are inclusion in libc_a_SOURCES through argz/Makefile.inc and successful libc archive compilation. Useful tests exercise empty vectors, allocation failure paths, boundary entries, and mutation of first, middle, and last entries.
