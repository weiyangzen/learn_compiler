# Research: sources/sparse/compat/mmap-blob.c

## Purpose
This shared implementation provides mmap-backed blob allocation for compatible Unix-like platforms.

## Important APIs/data structures
It implements `blob_alloc` and `blob_free`. It maps anonymous private writable memory and, in debug builds, protects freed memory with `mprotect` instead of unmapping.

## Control flow
`blob_alloc` validates that size is compatible with `CHUNK`, calls `mmap`, and returns null on `MAP_FAILED`. `blob_free` validates size and address assumptions, then either `munmap`s or `mprotect`s the region.

## Dependencies
It depends on `sys/mman.h`, `sys/types.h`, `CHUNK`, `die`, and `MAP_ANON`/`MAP_ANONYMOUS` availability.

## Integration points
Included by `compat-linux.c` and reused by BSD/Solaris through that wrapper. It backs `allocate.c` blob storage on default Unix-like builds.

## Risks
The validation expression `size & ~CHUNK` is strict and assumes expected chunk values. Address validation is unusual and may be sensitive to mapping alignment. Debug mode intentionally leaks/protects memory for fault detection.

## Test/build signals
Default Linux builds and allocator-heavy validation tests exercise this implementation.
