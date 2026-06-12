# Research: sources/newlib-cygwin/newlib/libc/argz/argz_delete.c

## Purpose
This file removes one entry from an argz vector in place.

## Important APIs/Data Structures
The exported API is argz_delete(char **argz, size_t *argz_len, char *entry). The core data structure is an argz/envz buffer: a char array of adjacent NUL-terminated strings tracked by a size_t length.

## Control Flow
When entry is non-NULL, measures the entry, memmoves trailing bytes down, shrinks the length, and reallocates to the new size.

## Dependencies
It depends on the public argz.h/envz.h API where applicable, sys/types.h for size_t/error_t, string.h for byte/string operations, stdlib.h allocation routines, errno.h error codes, and the private buf_findstr helper where named.

## Integration Points
The argz files are compiled through libc/argz/Makefile.inc for non-ELIX level 1 builds and provide the NUL-separated vector substrate used directly by envz helpers.

## Risks
It reallocates before the explicit zero-length free path; realloc(ptr, 0) behavior is implementation-dependent and may make the subsequent free(NULL/non-NULL) branch fragile.

## Test/Build Signals
Build signals are inclusion in libc_a_SOURCES through argz/Makefile.inc and successful libc archive compilation. Useful tests exercise empty vectors, allocation failure paths, boundary entries, and mutation of first, middle, and last entries.
