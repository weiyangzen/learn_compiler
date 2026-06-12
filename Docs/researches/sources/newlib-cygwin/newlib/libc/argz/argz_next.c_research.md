# Research: sources/newlib-cygwin/newlib/libc/argz/argz_next.c

## Purpose
This file iterates through entries in a NUL-separated argz buffer.

## Important APIs/Data Structures
The exported API is argz_next(char *argz, size_t argz_len, const char *entry). The core data structure is an argz/envz buffer: a char array of adjacent NUL-terminated strings tracked by a size_t length.

## Control Flow
Returns argz for the initial NULL entry when the buffer is non-empty; otherwise advances past the current entry's NUL and checks the buffer end.

## Dependencies
It depends on the public argz.h/envz.h API where applicable, sys/types.h for size_t/error_t, string.h for byte/string operations, stdlib.h allocation routines, errno.h error codes, and the private buf_findstr helper where named.

## Integration Points
The argz files are compiled through libc/argz/Makefile.inc for non-ELIX level 1 builds and provide the NUL-separated vector substrate used directly by envz helpers.

## Risks
It trusts entry to belong to the argz buffer; a foreign pointer can walk unrelated memory before the bounds check.

## Test/Build Signals
Build signals are inclusion in libc_a_SOURCES through argz/Makefile.inc and successful libc archive compilation. Useful tests exercise empty vectors, allocation failure paths, boundary entries, and mutation of first, middle, and last entries.
