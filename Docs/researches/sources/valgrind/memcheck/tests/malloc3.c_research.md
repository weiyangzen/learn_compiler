# Research: sources/valgrind/memcheck/tests/malloc3.c

## Purpose
Checks plausible behavior and diagnostics for zero-sized and nonsensical allocation sizes.

## Important APIs/data structures
Uses `malloc`, `calloc`, `free`, and prints returned pointer values cast to integer.

## Control flow
The program calls `malloc(0)`, `malloc(-1)`, `calloc(0,1)`, `calloc(0,-1)`, and `calloc(-1,-1)`, printing and freeing each returned pointer.

## Dependencies
Depends on libc allocator semantics and Memcheck's replacement allocator.

## Integration points
Targets Memcheck handling of allocation APIs with zero or overflow-prone sizes.

## Risks
Negative constants convert to huge unsigned allocation sizes. The comment notes that calloc overflow checking suppresses an older warning expectation.

## Test/build signals
Output consists of pointer values; Memcheck should handle free on null or failed allocations without secondary errors.
