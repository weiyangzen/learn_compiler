# Research: sources/valgrind/memcheck/tests/malloc_usable.c

## Purpose
Checks Memcheck's `malloc_usable_size` behavior for allocated, null, and invalid pointers.

## Important APIs/data structures
Uses `malloc_usable_size` from `tests/malloc.h`, `malloc`, and assertions.

## Control flow
On non-Darwin and non-Solaris platforms, allocates 99 bytes and asserts that usable size is exactly 99, then asserts null and invalid pointer queries return zero.

## Dependencies
Depends on platform guards and Valgrind's replacement implementation of `malloc_usable_size`.

## Integration points
Tests that Memcheck reports the requested allocation size rather than exposing allocator slop as usable.

## Risks
The test is skipped on platforms where the API semantics differ. Passing an invalid pointer to real libc would be unsafe; this relies on Valgrind's replacement behavior.

## Test/build signals
Assertions are the only signal; a clean run means Memcheck's usable-size wrapper matches expectations.
