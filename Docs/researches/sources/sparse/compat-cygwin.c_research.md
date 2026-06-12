# Research: sources/sparse/compat-cygwin.c

## Purpose
This file implements sparse compatibility functions for Cygwin.

## Important APIs/data structures
It defines `blob_alloc`, `blob_free`, and `string_to_ld`. `blob_alloc` rounds to 4096-byte pages, uses anonymous private `mmap`, and zeroes memory. `string_to_ld` falls back to `strtod`.

## Control flow
Allocation rounds size, maps memory, converts `MAP_FAILED` to null, and clears the mapping. Free rounds size the same way and calls `munmap`.

## Dependencies
It depends on Cygwin `sys/mman.h`, libc allocation/string APIs, and sparse headers.

## Integration points
The Makefile selects `compat-cygwin.o` when `OS=cygwin`, providing the low-level allocation contract for `allocate.c`.

## Risks
Using `strtod` instead of true long-double parsing loses precision. Page-size rounding differs from the strict `CHUNK` checks in mmap-blob.

## Test/build signals
Build and validation under Cygwin confirm mapping behavior and literal floating conversion are acceptable.
