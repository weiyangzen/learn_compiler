# Research: sources/sparse/compat-linux.c

## Purpose
This file provides Linux compatibility functions by composing shared mmap allocation and `strtold` implementations.

## Important APIs/data structures
It defines `_GNU_SOURCE`, includes sparse headers, and includes `compat/mmap-blob.c` plus `compat/strtold.c`, thereby exposing `blob_alloc`, `blob_free`, and `string_to_ld`.

## Control flow
Runtime logic is in the included implementation files. This file selects those implementations for Linux.

## Dependencies
It depends on Linux/POSIX mmap behavior, C99 `strtold`, `lib.h`, and `allocate.h`.

## Integration points
The Makefile's default `OS=linux` builds this object, making it the default provider for allocator blobs and long-double conversion.

## Risks
Including implementation `.c` files means symbols are compiled into each platform wrapper that includes them. `_GNU_SOURCE` can affect headers and feature exposure.

## Test/build signals
Default `make all` and validation on Linux exercise this path.
