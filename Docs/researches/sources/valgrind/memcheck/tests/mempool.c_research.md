# Research: sources/valgrind/memcheck/tests/mempool.c

## Purpose
Exercises Memcheck custom memory pool client requests, including redzones, nested pool levels, and invalid access after pool pop.

## Important APIs/data structures
Defines `level_list` and `pool` structures, `SUPERBLOCK_SIZE`, `REDZONE_SIZE`, and functions `make_pool`, `push`, `pop`, `destroy_pool`, and `allocate`. Uses `VALGRIND_CREATE_MEMPOOL`, `VALGRIND_MEMPOOL_ALLOC`, `VALGRIND_DESTROY_MEMPOOL`, and `VALGRIND_MAKE_MEM_NOACCESS`.

## Control flow
Creates a pool, pushes an allocation level, allocates two blocks, pushes a nested level, allocates two more blocks, performs valid writes, redzone writes, pops the nested pool, then writes to popped allocations and still-valid outer allocations.

## Dependencies
Depends on Valgrind Memcheck client requests, `tests/sys_mman.h`, and either malloc-backed or mmap-backed allocation depending on `USE_MMAP`.

## Integration points
Directly tests Memcheck's custom allocator/mempool tracking used by programs with arena allocators.

## Risks
The final `pop` and destroy calls are commented out, so leak reports may appear depending on harness options. `USE_MMAP` is fixed to malloc-backed behavior here.

## Test/build signals
Memcheck should distinguish valid pool writes, redzone violations, and invalid writes to allocations invalidated by `pop`.
