# Research: sources/valgrind/memcheck/tests/mmaptest.c

## Purpose
Small regression test around mapping a directory file descriptor.

## Important APIs/data structures
Uses `mkdir`, `open`, `mmap`, and `rmdir` with `tests/sys_mman.h`.

## Control flow
Creates a directory named `dir`, opens it read-only, attempts to mmap 4711 bytes from the directory fd, removes the directory, and exits.

## Dependencies
Depends on POSIX filesystem calls and mmap constants from the test header.

## Integration points
Touches Valgrind's mmap syscall handling for unusual but possible file descriptor types.

## Risks
The file descriptor is not closed and the mmap result is ignored. Existing `dir` in the working directory would affect setup.

## Test/build signals
The test is expected to run without crashing Valgrind even if the mmap syscall fails natively.
