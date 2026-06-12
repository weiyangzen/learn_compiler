# Research: sources/valgrind/memcheck/tests/memmem.c

## Purpose
Validates `memmem` behavior across empty needles, short haystacks, repeated matches, and platform-specific semantics.

## Important APIs/data structures
Uses helper `create_mem`, raw heap buffers without terminating nulls, `memmem`, `assert`, `malloc`, `memcpy`, and `free`.

## Control flow
The test allocates haystack and needle buffers for several scenarios, asserts expected return pointers or null, and frees each pair before moving to the next case.

## Dependencies
Depends on `_GNU_SOURCE`, `../../config.h`, and platform guards for Darwin/Solaris empty-needle behavior.

## Integration points
Tests Valgrind's wrapper/replacement for `memmem` and precise bounds checking of non-string byte ranges.

## Risks
`memmem` semantics differ for empty needles across platforms, explicitly handled with preprocessor branches.

## Test/build signals
Assertions are the signal. A clean run indicates wrapper behavior matches platform expectations.
