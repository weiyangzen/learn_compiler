# Research: sources/newlib-cygwin/newlib/libc/argz/envz_merge.c

## Purpose
This file merges one envz vector into another with optional overriding.

## Important APIs/Data Structures
The exported API is envz_merge(char **envz, size_t *envz_len, const char *envz2, size_t envz2_len, int override). The core data structure is an argz/envz buffer: a char array of adjacent NUL-terminated strings tracked by a size_t length.

## Control Flow
Iterates envz2 with argz_next; without override it appends missing entries, with override it splits name/value and delegates to envz_add.

## Dependencies
It depends on the public argz.h/envz.h API where applicable, sys/types.h for size_t/error_t, string.h for byte/string operations, stdlib.h allocation routines, errno.h error codes, and the private buf_findstr helper where named.

## Integration Points
The argz files are compiled through libc/argz/Makefile.inc for non-ELIX level 1 builds and provide the NUL-separated vector substrate used directly by envz helpers.

## Risks
strdup results are not checked before strchr, so allocation failure can dereference NULL rather than returning ENOMEM.

## Test/Build Signals
Build signals are inclusion in libc_a_SOURCES through argz/Makefile.inc and successful libc archive compilation. Useful tests exercise empty vectors, allocation failure paths, boundary entries, and mutation of first, middle, and last entries.
