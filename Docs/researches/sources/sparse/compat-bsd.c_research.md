# Research: sources/sparse/compat-bsd.c

## Purpose
This file provides BSD compatibility by reusing the Linux compatibility implementation.

## Important APIs/data structures
It exposes the same functions as `compat-linux.c` through inclusion: `blob_alloc`, `blob_free`, and `string_to_ld`.

## Control flow
There is no local logic beyond including `compat-linux.c`.

## Dependencies
It depends on BSD systems supporting the mmap and strtold behavior expected by `compat-linux.c`.

## Integration points
The Makefile builds `compat-bsd.o` when `OS=bsd`, satisfying `compat.h` for allocator and long-double parsing.

## Risks
Including a `.c` file couples BSD behavior exactly to Linux behavior; platform divergences must be handled in the shared included implementation or split later.

## Test/build signals
Building with `OS=bsd` and running sparse validation on BSD-like hosts are the main signals.
