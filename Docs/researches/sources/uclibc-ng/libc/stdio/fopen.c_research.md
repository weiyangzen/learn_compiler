# Research: sources/uclibc-ng/libc/stdio/fopen.c

## Purpose
Implements public `fopen` by delegating to shared `_stdio_fopen`.

## Important APIs/Data Structures
`fopen(const char *filename, const char *mode)` calls `_stdio_fopen((intptr_t)filename, mode, NULL, FILEDES_ARG)` and exports a hidden libc definition.

## Control Flow
There is no local mode parsing; control flows directly to `_fopen.c` with normal-file sentinel fd.

## Dependencies
Depends on `_stdio.h` and `_stdio_fopen`.

## Integration Points
Thin public entry point over the shared stream-opening engine.

## Risks
Correctness depends entirely on `_stdio_fopen`; this wrapper must pass the right sentinel for normal vs large-file builds.

## Test/Build Signals
Tests should cover public `fopen` modes and error handling through `_stdio_fopen`.
