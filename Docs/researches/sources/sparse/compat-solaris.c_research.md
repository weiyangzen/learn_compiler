# Research: sources/sparse/compat-solaris.c

## Purpose
This file provides Solaris compatibility by reusing the Linux compatibility implementation.

## Important APIs/data structures
It exposes `blob_alloc`, `blob_free`, and `string_to_ld` via inclusion of `compat-linux.c`.

## Control flow
There is no local control flow.

## Dependencies
It depends on Solaris providing the mmap and conversion behavior expected by the included Linux implementation or compatible substitutes through headers.

## Integration points
The Makefile can build this as `compat-solaris.o` when `OS=solaris`.

## Risks
The file assumes Linux-compatible implementation details on Solaris. Any missing `strtold` or mmap flag differences will surface at compile or runtime.

## Test/build signals
Build and validation under Solaris are needed; default Linux builds do not exercise this file separately.
