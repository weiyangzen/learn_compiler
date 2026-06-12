# Research: sources/valgrind/memcheck/tests/metadata.c

## Purpose
Demonstrates copying Memcheck definedness metadata from one memory region to another.

## Important APIs/data structures
Uses heap arrays `a`, `b`, `v`, `VALGRIND_GET_VBITS`, `VALGRIND_SET_VBITS`, and integer accumulation.

## Control flow
Initializes all elements of `a` except index 5, initializes all of `b`, copies validity bits for `a` into `v`, prints them, applies those validity bits to `b`, then sums `b` and branches on the undefined result.

## Dependencies
Depends on Valgrind Memcheck metadata client requests from `../memcheck.h`.

## Integration points
Tests low-level Memcheck APIs for reading and writing V bits, useful for tools or runtimes that need to mirror definedness.

## Risks
The heap arrays are not freed; leak output is secondary. The branch on `sum` is intentionally undefined.

## Test/build signals
`GET` and `SET` should report success. Memcheck should complain when the sum involving `b[5]` is used in a conditional.
