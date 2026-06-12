# Research: sources/valgrind/memcheck/tests/memcmptest.c

## Purpose
Tests `memcmp` over a range that extends beyond initialized string bytes but remains inside allocated memory.

## Important APIs/data structures
Uses global `char *s1`, `s2`, `malloc`, `strcpy`, `memcmp`, and `printf`.

## Control flow
Allocates two ten-byte buffers, copies the six-character string including terminator into each, compares eight bytes, and prints whether they differ.

## Dependencies
Depends on libc `memcmp`; comments note that glibc may alias `memcmp` and `bcmp`, affecting reported function names.

## Integration points
Exercises Memcheck's reporting for uninitialized bytes read by comparison functions.

## Risks
The comparison reads initialized string bytes plus uninitialized tail bytes, so result content is undefined. The buffers are not freed.

## Test/build signals
Memcheck should report use of uninitialized bytes in `memcmp`/`bcmp`; stdout likely prints `same (?!)`.
