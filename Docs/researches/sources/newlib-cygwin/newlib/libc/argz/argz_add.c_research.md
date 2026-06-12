# Research: sources/newlib-cygwin/newlib/libc/argz/argz_add.c

## Purpose
This file appends one C string to an existing argz vector.

## Important APIs/Data Structures
The exported API is argz_add(char **argz, size_t *argz_len, const char *str). The core data structure is an argz/envz buffer: a char array of adjacent NUL-terminated strings tracked by a size_t length.

## Control Flow
Ignores NULL input, grows *argz_len by strlen(str)+1, reallocates the buffer, and memcpy's the new NUL-terminated entry at the previous end.

## Dependencies
It depends on the public argz.h/envz.h API where applicable, sys/types.h for size_t/error_t, string.h for byte/string operations, stdlib.h allocation routines, errno.h error codes, and the private buf_findstr helper where named.

## Integration Points
The argz files are compiled through libc/argz/Makefile.inc for non-ELIX level 1 builds and provide the NUL-separated vector substrate used directly by envz helpers.

## Risks
The realloc assignment overwrites the only caller-visible pointer on ENOMEM, so callers can lose the old allocation if allocation fails.

## Test/Build Signals
Build signals are inclusion in libc_a_SOURCES through argz/Makefile.inc and successful libc archive compilation. Useful tests exercise empty vectors, allocation failure paths, boundary entries, and mutation of first, middle, and last entries.
