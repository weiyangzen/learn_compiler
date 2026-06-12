# Research: sources/uclibc-ng/libc/stdio/fopen64.c

## Purpose
Selector file that builds `fopen64` by reusing `fopen.c` with large-file settings.

## Important APIs/Data Structures
Defines `__DO_LARGEFILE`, remaps `fopen` to `fopen64`, sets `FILEDES_ARG` to `-2`, then includes `fopen.c`.

## Control Flow
Compile-time substitution routes public `fopen64` to `_stdio_fopen` with the large-file sentinel.

## Dependencies
Depends on `fopen.c`, `_stdio.h`, and large-file support.

## Integration Points
Provides the LFS variant of file opening without duplicating code.

## Risks
Sentinel mismatch would silently lose `O_LARGEFILE` behavior.

## Test/Build Signals
Build should export `fopen64`; tests should open large files and verify mode handling matches `fopen`.
