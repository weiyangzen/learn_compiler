# Research: sources/newlib-cygwin/newlib/libc/argz/argz_create_sep.c

## Purpose
This file builds an argz vector by splitting one string on a delimiter byte.

## Important APIs/Data Structures
The exported API is argz_create_sep(const char *string, int sep, char **argz, size_t *argz_len). The core data structure is an argz/envz buffer: a char array of adjacent NUL-terminated strings tracked by a size_t length.

## Control Flow
Duplicates the source string once to count strsep tokens, allocates the final argz buffer, duplicates the source again, and copies each token plus NUL.

## Dependencies
It depends on the public argz.h/envz.h API where applicable, sys/types.h for size_t/error_t, string.h for byte/string operations, stdlib.h allocation routines, errno.h error codes, and the private buf_findstr helper where named.

## Integration Points
The argz files are compiled through libc/argz/Makefile.inc for non-ELIX level 1 builds and provide the NUL-separated vector substrate used directly by envz helpers.

## Risks
The first strdup is not checked for NULL before strsep, and allocation failure after that can leak the duplicate.

## Test/Build Signals
Build signals are inclusion in libc_a_SOURCES through argz/Makefile.inc and successful libc archive compilation. Useful tests exercise empty vectors, allocation failure paths, boundary entries, and mutation of first, middle, and last entries.
