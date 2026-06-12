# Research: sources/valgrind/memcheck/tests/amd64-freebsd/reallocf.c

## Purpose
FreeBSD amd64 regression test for Memcheck behavior around `reallocf`, especially leak accounting when failed reallocation frees the original pointer.

## Important APIs/Data Structures
Uses `reallocf`, `realloc`, `free`, `errno`, `ENOMEM`, `assert`, and Memcheck leak-check client macros.

## Control Flow
Runs an initial leak check, allocates with `reallocf`, checks added leaks, calls `reallocf(pi, 0)`, frees the result, checks changed leaks, allocates with `realloc`, then calls `reallocf` with an enormous size and asserts failure with `ENOMEM` and a `NULL` pointer.

## Dependencies
Depends on FreeBSD-specific `reallocf` semantics and Memcheck allocation replacement/leak tracking.

## Integration Points
Built only in the amd64 FreeBSD directory and paired with `reallocf.vgtest`/`.stderr.exp`.

## Risks
`reallocf` frees on failure, unlike `realloc`; confusing the two would create wrong assertions or leak expectations. Huge allocation behavior must remain deterministic enough for the harness.

## Test/Build Signals
Passing signal is expected leak-check deltas and assertion completion.
