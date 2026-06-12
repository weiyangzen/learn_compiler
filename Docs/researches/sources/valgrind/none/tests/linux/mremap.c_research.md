# Research: sources/valgrind/none/tests/linux/mremap.c

## Purpose
This test exercises Linux `mremap()` on anonymous mappings across shrink, grow, fixed, may-move, and constrained growth cases. It is intended to catch address-space bookkeeping mistakes in remap handling.

## Important APIs/data structures
The helper `mkmap()` uses `mmap()` and `munmap()` from `tests/sys_mman.h` to maintain one current anonymous private mapping. `main()` calls `mremap()` with old/new sizes and flags including `MREMAP_MAYMOVE`.

## Control flow
Each test case creates a 1 MB mapping, calls `mremap()` with a scenario-specific size and flag set, reports errors with `perror()` or unexpected movement with `fprintf(stderr, ...)`, and unmaps the resulting region. Constrained cases unmap a page halfway through the source region before trying to grow from the first 512 KB to 1 MB.

## Dependencies
The file requires `_GNU_SOURCE`, Linux `mremap()`, and the local `tests/sys_mman.h` portability wrapper. It assumes page-level unmapping inside a larger mapping is meaningful.

## Integration points
The test directly exercises Valgrind's mapping table updates for `mremap()`: shrinking without movement, growing in place or moving, and handling holes near the source mapping.

## Risks
Address placement is kernel-dependent, so the test prints only unexpected movement/errors rather than fixed addresses. Some grow-without-move cases can depend on surrounding virtual address availability.

## Test/build signals
Build requires Linux/GNU mapping APIs. Runtime success is mostly quiet; stderr output from `perror()` or unexpected movement messages identifies a remap behavior mismatch.
