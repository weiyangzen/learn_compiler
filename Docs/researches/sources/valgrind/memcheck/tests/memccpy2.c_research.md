# Research: sources/valgrind/memcheck/tests/memccpy2.c

## Purpose
Exercises `memccpy` overlap and boundary cases.

## Important APIs/data structures
Uses `strdup`, `strlen`, `memccpy`, `sprintf`, assertions, and `free`.

## Control flow
The program creates a mutable string, performs overlapping copies in both directions, resets the string between cases, checks a partial copy that returns into the destination, verifies zero-length copy returns null, verifies not-found copy returns null, then frees the buffer.

## Dependencies
Depends on libc `memccpy` semantics and the test's platform support for overlapping-call diagnostics.

## Integration points
Targets Memcheck handling of memory-copy functions where source and destination overlap or no bytes are copied.

## Risks
Overlapping `memccpy` is not valid portable use; diagnostics may depend on interceptor behavior.

## Test/build signals
Assertions verify the return pointer for selected valid semantics. Memcheck should flag problematic overlapping accesses if expected by the harness.
