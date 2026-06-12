# Research: sources/valgrind/memcheck/tests/origin1-yes.c

## Purpose
Comprehensive origin-tracking test for undefined values from supported sources and defined values from known-safe sources.

## Important APIs/data structures
Uses stack locals, `malloc`, `realloc`, `calloc`, anonymous `mmap`, `VALGRIND_MALLOCLIKE_BLOCK`, `VALGRIND_MAKE_MEM_UNDEFINED`, and global accumulator `x`.

## Control flow
The program triggers eight undefined-value conditional cases: stack, modified stack, 64-bit stack, malloc, realloc growth, custom malloc-like block, disabled brk case, and explicit undefined marking. It then checks three defined cases: calloc, zeroed malloc-like block, and mmap.

## Dependencies
Depends on Memcheck client requests, `tests/sys_mman.h`, and assumptions about primitive type sizes.

## Integration points
Targets Memcheck's `--track-origins` machinery across allocation classes and manual client requests.

## Risks
The brk origin case is intentionally disabled due to platform instability. Many allocations are intentionally not freed because origin diagnostics are the focus.

## Test/build signals
Memcheck with origin tracking should attribute the undefined conditional errors to the correct source categories and remain quiet for the defined cases.
