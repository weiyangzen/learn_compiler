# Research: sources/valgrind/memcheck/tests/realloc_size_zero.c

## Purpose

`realloc_size_zero.c` documents and tests Memcheck-visible behavior for `realloc` with size zero, both for an existing allocation and for a null pointer.

## Important APIs and Data Structures

The program uses `char *p`, `void *ptr = NULL`, volatile `size_t size = 0U`, `malloc`, `realloc`, `free`, `errno`, `printf`, and `perror`.

## Control Flow

`main` allocates 1024 bytes, resets `errno`, calls `realloc(p, 0)`, prints whether the result is null, reports `errno` if set, and frees any non-null result. It then repeats a zero-size realloc through `realloc(NULL, size)`.

## Dependencies

It depends on `stdio`, `stdlib`, and `errno`. Behavior is partly allocator- and platform-defined, so expected output files usually encode the supported local semantics.

## Integration Points

The file integrates with Memcheck's malloc replacement behavior and its handling of zero-size allocation requests.

## Risks

The C/POSIX semantics around `realloc(ptr, 0)` vary, and some allocators return null while others return a freeable unique pointer. The test prints observed behavior rather than asserting one universal result.

## Test and Build Signals

Signals are deterministic stdout for the platform under test and absence of invalid free or mismatch diagnostics when non-null zero-size results are freed.
