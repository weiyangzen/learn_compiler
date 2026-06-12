# Research: sources/uclibc-ng/libc/stdio/_fopen.c

## Purpose
Shared implementation for `fopen`, `fopen64`, `fdopen`, `freopen`-style callers, and custom stream setup.

## Important APIs/Data Structures
`_stdio_fopen(intptr_t fname_or_mode, const char *mode, FILE *stream, int filedes)` parses mode strings, opens or adopts fds, initializes `FILE`, buffers, orientation, locks, and open-list links.

## Control Flow
It parses `r/w/a`, `+`, `optional b`, and feature flags such as exclusive, large-file, close-on-exec; allocates or reuses a stream; opens/adopts the fd; sets mode flags; allocates buffers; initializes lock/list state.

## Dependencies
Depends on `_stdio.h`, `open`, `fcntl`, `isatty`, malloc/free, and config macros for LFS, threads, buffering, and extensions.

## Integration Points
Core integration point for public `fopen.c`, `fopen64.c`, `fdopen.c`, `and fopencookie.c`.

## Risks
Mode parsing and fd compatibility checks are compatibility-sensitive; failures must free only owned buffers/files and preserve freopen semantics.

## Test/Build Signals
Tests should cover every mode string, append semantics, close-on-exec/exclusive flags when enabled, fdopen flag mismatch, allocation failure, tty line buffering, and open-list insertion.
