# Research: sources/uclibc-ng/libc/stdio/_trans2r.c

## Purpose
Handles transition of a stream into reading mode and optionally narrow/wide orientation.

## Important APIs/Data Structures
`__stdio_trans2r` or `__stdio_trans2r_o` returns `0` on success or `EOF` after setting error/errno.

## Control Flow
It validates orientation, rejects write-only streams, optionally commits pending writes for auto read/write transition, clears writing state, and marks reading.

## Dependencies
Depends on `_stdio.h`, buffering macros, EBADF, and optional wchar orientation flags.

## Integration Points
Called by input functions such as `fgetc`, `fgetwc`, scanf, and read-side helpers before consuming data.

## Risks
C99 read-after-write rules are either enforced or relaxed by configuration; wrong behavior can hide undefined application usage.

## Test/Build Signals
Tests should cover read-only, write-only, read/write update streams with and without auto transition, and wide/narrow orientation conflicts.
