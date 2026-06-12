# Research: sources/newlib-cygwin/newlib/libc/argz/envz_entry.c

## Purpose
This file finds the full envz entry matching a variable name.

## Important APIs/Data Structures
The exported API is envz_entry(const char *envz, size_t envz_len, const char *name). The core data structure is an argz/envz buffer: a char array of adjacent NUL-terminated strings tracked by a size_t length.

## Control Flow
Uses _buf_findstr to locate name occurrences, accepts only matches followed by '=' or NUL, then walks backward to the entry start.

## Dependencies
It depends on the public argz.h/envz.h API where applicable, sys/types.h for size_t/error_t, string.h for byte/string operations, stdlib.h allocation routines, errno.h error codes, and the private buf_findstr helper where named.

## Integration Points
The argz files are compiled through libc/argz/Makefile.inc for non-ELIX level 1 builds and provide the NUL-separated vector substrate used directly by envz helpers.

## Risks
Substring matches are filtered only after the scan, so repeated partial-name hits can make lookup slower and depend on careful buffer advancement.

## Test/Build Signals
Build signals are inclusion in libc_a_SOURCES through argz/Makefile.inc and successful libc archive compilation. Useful tests exercise empty vectors, allocation failure paths, boundary entries, and mutation of first, middle, and last entries.
