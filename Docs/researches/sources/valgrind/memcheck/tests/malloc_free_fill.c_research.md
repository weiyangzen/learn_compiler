# Research: sources/valgrind/memcheck/tests/malloc_free_fill.c

## Purpose
Validates Memcheck `--malloc-fill` and `--free-fill` behavior.

## Important APIs/data structures
Uses `malloc`, `free`, `realloc`, `calloc`, assertions, and `VALGRIND_MAKE_MEM_DEFINED` to inspect bytes that Memcheck would otherwise treat as undefined or inaccessible.

## Control flow
The test checks initial malloc fill, free fill, realloc-to-larger old and new regions, realloc-to-smaller freed tail behavior, and calloc zero fill.

## Dependencies
Requires the test to run with `--malloc-fill=0x55` and `--free-fill=0x77`; includes `../memcheck.h`.

## Integration points
Exercises Memcheck allocator fill options and their interaction with realloc and calloc.

## Risks
Reads after free are intentional and are made defined specifically for fill-value inspection. A typo asserts `r` after `calloc` instead of `a`, but prior code keeps `r` non-null.

## Test/build signals
Expected stderr prints `PASSED` lines for malloc-filled, free-filled, and zero-filled checks.
