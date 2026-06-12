# Research: sources/valgrind/massif/tests/custom_alloc.c

## Purpose
This fixture validates Massif support for custom allocators annotated with Valgrind MALLOCLIKE and FREELIKE client requests.

## Important APIs and Data Structures
- Uses `mmap` through `tests/sys_mman.h` to obtain 100000-byte superblocks.
- Defines `custom_alloc` with an 8-byte redzone and static bump-pointer state.
- Uses `VALGRIND_MALLOCLIKE_BLOCK` and `VALGRIND_FREELIKE_BLOCK`.
- Also uses ordinary `malloc`/`free` for comparison.

## Control Flow
- `get_superblock` maps executable/read/write anonymous memory and asserts success.
- `custom_alloc` obtains a new superblock when the current one lacks space, returns an interior pointer after the redzone, advances the heap pointer, and tells Valgrind about the logical block.
- `custom_free` does not unmap memory; it only tells Valgrind the block is freed.
- `main` allocates/frees two custom blocks and two ordinary heap blocks.

## Dependencies
- Depends on Valgrind client-request headers and test mmap abstraction.
- Requires a platform supporting the requested anonymous mmap flags.

## Integration Points
- Exercises `ms_handle_client_request` cases for MALLOCLIKE and FREELIKE blocks.
- Confirms custom allocation stack attribution differs from replacement malloc attribution because Massif does not exclude the first stack entry for client requests.

## Risks
- Pointer arithmetic on `void*` is a GNU C extension.
- The mapped superblocks are never unmapped; the test relies on process exit for cleanup.
- Redzone accounting must remain consistent between the allocator and client requests.

## Test/Build Signals
- Passing output shows custom allocator contexts and ordinary malloc contexts with expected 400/800-byte sizes.
