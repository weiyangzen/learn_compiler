# Research: sources/newlib-cygwin/newlib/libc/argz/argz_extract.c

## Purpose
This file creates an argv pointer array that references entries inside an existing argz buffer.

## Important APIs/Data Structures
The exported API is argz_extract(char *argz, size_t argz_len, char **argv). The core data structure is an argz/envz buffer: a char array of adjacent NUL-terminated strings tracked by a size_t length.

## Control Flow
Uses argz_count for the final NULL slot, scans backward for internal NUL separators, fills argv entries, and terminates the array.

## Dependencies
It depends on the public argz.h/envz.h API where applicable, sys/types.h for size_t/error_t, string.h for byte/string operations, stdlib.h allocation routines, errno.h error codes, and the private buf_findstr helper where named.

## Integration Points
The argz files are compiled through libc/argz/Makefile.inc for non-ELIX level 1 builds and provide the NUL-separated vector substrate used directly by envz helpers.

## Risks
For an empty argz_len, it still writes argv[0] = &argz[0], so callers must pass a valid buffer and sufficient argv storage.

## Test/Build Signals
Build signals are inclusion in libc_a_SOURCES through argz/Makefile.inc and successful libc archive compilation. Useful tests exercise empty vectors, allocation failure paths, boundary entries, and mutation of first, middle, and last entries.
