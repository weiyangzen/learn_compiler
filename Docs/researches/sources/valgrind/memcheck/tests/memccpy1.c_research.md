# Research: sources/valgrind/memcheck/tests/memccpy1.c

## Purpose
Provides a normal-behavior exercise for `memccpy` using a cppreference-style example.

## Important APIs/data structures
Uses `strdup`, `memccpy`, `isprint`, `putchar`, and stack buffers for copied text.

## Control flow
First loops over terminal characters and copies until each terminal is found or the buffer is filled. Then copies star names up to spaces into a destination buffer until done or full.

## Dependencies
Depends on libc `memccpy`, `strdup`, and character classification APIs.

## Integration points
Exercises Memcheck's libc wrapper/replacement for `memccpy` in valid scenarios with bounded copies and return-pointer handling.

## Risks
The duplicated source string is not freed, so leak-checking options may observe it. The focus is functional copying behavior rather than memory cleanup.

## Test/build signals
Expected stdout shows copied prefixes for each terminal and a combined list of star names.
