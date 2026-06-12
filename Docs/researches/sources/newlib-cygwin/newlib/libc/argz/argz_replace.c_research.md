# Research: sources/newlib-cygwin/newlib/libc/argz/argz_replace.c

## Purpose
This file replaces every byte-string occurrence inside an argz buffer.

## Important APIs/Data Structures
The exported API is argz_replace(char **argz, size_t *argz_len, const char *str, const char *with, unsigned *replace_count). The core data structure is an argz/envz buffer: a char array of adjacent NUL-terminated strings tracked by a size_t length.

## Control Flow
First scans with _buf_findstr to count matches and compute the new length, then builds a temporary replacement buffer and copies it back through realloc.

## Dependencies
It depends on the public argz.h/envz.h API where applicable, sys/types.h for size_t/error_t, string.h for byte/string operations, stdlib.h allocation routines, errno.h error codes, and the private buf_findstr helper where named.

## Integration Points
The argz files are compiled through libc/argz/Makefile.inc for non-ELIX level 1 builds and provide the NUL-separated vector substrate used directly by envz helpers.

## Risks
An empty search string is not guarded and can make _buf_findstr report zero-length matches without making progress.

## Test/Build Signals
Build signals are inclusion in libc_a_SOURCES through argz/Makefile.inc and successful libc archive compilation. Useful tests exercise empty vectors, allocation failure paths, boundary entries, and mutation of first, middle, and last entries.
