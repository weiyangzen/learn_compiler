# Research: sources/newlib-cygwin/newlib/libc/argz/envz_add.c

## Purpose
This file adds or replaces a NAME or NAME=VALUE entry in an envz vector.

## Important APIs/Data Structures
The exported API is envz_add(char **envz, size_t *envz_len, const char *name, const char *value). The core data structure is an argz/envz buffer: a char array of adjacent NUL-terminated strings tracked by a size_t length.

## Control Flow
Removes any existing name, builds a temporary name=value string when value is non-NULL, then delegates insertion to argz_add.

## Dependencies
It depends on the public argz.h/envz.h API where applicable, sys/types.h for size_t/error_t, string.h for byte/string operations, stdlib.h allocation routines, errno.h error codes, and the private buf_findstr helper where named.

## Integration Points
The argz files are compiled through libc/argz/Makefile.inc for non-ELIX level 1 builds and provide the NUL-separated vector substrate used directly by envz helpers.

## Risks
It removes the old entry before allocating the replacement, so ENOMEM can leave the environment vector missing the previous value.

## Test/Build Signals
Build signals are inclusion in libc_a_SOURCES through argz/Makefile.inc and successful libc archive compilation. Useful tests exercise empty vectors, allocation failure paths, boundary entries, and mutation of first, middle, and last entries.
