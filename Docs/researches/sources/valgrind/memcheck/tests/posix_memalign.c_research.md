# Research: sources/valgrind/memcheck/tests/posix_memalign.c

## Purpose

`posix_memalign.c` validates Memcheck's replacement allocator behavior for `posix_memalign`, including zero-size allocation, invalid alignments, and large power-of-two alignments.

## Important APIs and Data Structures

The key macro is `PM(a,b,c)`, wrapping `posix_memalign((void **)a, b, c)`. The test uses `int *p`, `int res`, `errno` constants, and alignment assertions based on casting `p` to `long`.

## Control Flow

On supported Darwin versions and non-Darwin systems, `main` calls `posix_memalign` with size zero, invalid alignments such as `-1`, `0`, `1`, `2`, `3`, `31`, `33`, `4095`, and `4097`, and valid alignments including pointer size, `32`, `4096`, `4 MiB`, and `16 MiB`. Valid results are checked for alignment and freed.

## Dependencies

It depends on feature-test macros for POSIX/XSI declarations, `stdlib`, `stdio`, `assert`, `errno`, `tests/malloc.h`, and `../../config.h` for platform guards.

## Integration Points

The test integrates with Memcheck's malloc replacement layer and platform conditionals for Darwin and Solaris allocator semantics.

## Risks

Zero-size `posix_memalign` behavior differs by platform, reflected by the Solaris branch. The test assumes `sizeof(long int) == sizeof(void *)` and that Valgrind's minimum malloc size can satisfy aligned zero-size behavior.

## Test and Build Signals

Successful execution is silent and exits zero. Failures are assertion failures for wrong return codes, nullness, or misalignment under Valgrind's replacement allocator.
