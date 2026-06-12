# Research: sources/sparse/compat-mingw.c

## Purpose
This file implements sparse compatibility functions for MinGW/Windows.

## Important APIs/data structures
It defines `blob_alloc`, `blob_free`, and `string_to_ld`. Allocation uses `malloc`, zeroes memory with `memset`, and frees with `free`; long-double conversion uses `strtod`.

## Control flow
`blob_alloc` allocates the requested size and zeroes it when successful. `blob_free` ignores the size and frees the pointer.

## Dependencies
It depends on Windows headers `windef.h` and `winbase.h`, standard allocation/string APIs, and sparse headers.

## Integration points
The Makefile selects `compat-mingw.o` when building for MinGW, replacing mmap-backed blobs with malloc-backed blobs.

## Risks
The allocator lacks mmap guard behavior and ignores `CHUNK` alignment checks. `strtod` loses long-double precision compared with platforms that have `strtold`.

## Test/build signals
MinGW compilation and validation tests are the primary signals; memory behavior differences should be watched in allocator-heavy tests.
