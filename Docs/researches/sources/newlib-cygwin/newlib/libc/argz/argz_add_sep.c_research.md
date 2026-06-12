# Research: sources/newlib-cygwin/newlib/libc/argz/argz_add_sep.c

## Purpose
This file splits a separator-delimited string and appends the resulting argz entries.

## Important APIs/Data Structures
The exported API is argz_add_sep(char **argz, size_t *argz_len, const char *str, int sep). The core data structure is an argz/envz buffer: a char array of adjacent NUL-terminated strings tracked by a size_t length.

## Control Flow
Calls argz_create_sep into a temporary argz buffer, grows the destination, reallocates it, and copies the temporary bytes after the old tail.

## Dependencies
It depends on the public argz.h/envz.h API where applicable, sys/types.h for size_t/error_t, string.h for byte/string operations, stdlib.h allocation routines, errno.h error codes, and the private buf_findstr helper where named.

## Integration Points
The argz files are compiled through libc/argz/Makefile.inc for non-ELIX level 1 builds and provide the NUL-separated vector substrate used directly by envz helpers.

## Risks
The temporary str_argz buffer is not freed after copying, so repeated use can leak memory.

## Test/Build Signals
Build signals are inclusion in libc_a_SOURCES through argz/Makefile.inc and successful libc archive compilation. Useful tests exercise empty vectors, allocation failure paths, boundary entries, and mutation of first, middle, and last entries.
