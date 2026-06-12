# Research: sources/valgrind/memcheck/tests/mempool2.c

## Purpose
Focuses on Memcheck descriptions of invalid addresses in custom memory pools, comparing malloc-backed and mmap-backed pools.

## Important APIs/data structures
Uses the same `pool` and `level_list` model as `mempool.c`, but parameterizes malloc versus mmap backing. Uses `VALGRIND_CREATE_MEMPOOL`, `VALGRIND_MEMPOOL_ALLOC`, `VALGRIND_MEMPOOL_FREE`, `VALGRIND_DESTROY_MEMPOOL`, and redzones.

## Control flow
Creates one malloc-backed and one mmap-backed pool, allocates from both, performs out-of-range reads, deliberately frees through an illegal pool handle, reads after pool frees, double frees both pool allocations, tests redzones on a stack superblock, then destroys both pools.

## Dependencies
Depends on Valgrind mempool client requests and `tests/sys_mman.h`.

## Integration points
Targets the quality and correctness of Memcheck diagnostics for custom pools, including address origin descriptions and redzone protection.

## Risks
Many reads are intentionally invalid and accumulated into `res`; inline assembly prevents optimization from removing them.

## Test/build signals
Expected stderr section headers separate diagnostic groups. Memcheck should report invalid reads, illegal mempool free, use-after-free, double-free, and redzone violations.
