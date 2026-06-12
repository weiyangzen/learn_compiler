# Research: sources/valgrind/none/tests/map_unmap.c

## Purpose
This test stresses mmap/munmap address reuse and partial unmapping. It allocates large anonymous mappings, frees them, then repeatedly remaps and unmaps pages in a pseudo-random order to ensure Valgrind's map table remains coherent.

## Important APIs/data structures
Global `pagesize` drives `PAGES` and `LEN`. Helpers are `domap()` for anonymous mappings, `nibblemap()` for page-by-page unmapping across a mapping, and `prmaps()` for dumping `/proc/<pid>/maps` on failure. Optional `TEST_MAP_HUGETLB` and `TEST_SHM_HUGETLB` blocks add huge-page coverage when manually enabled.

## Control flow
`main()` records two expected mapping addresses by mapping and unmapping two `LEN` regions. It then loops five times, expecting future mappings to reuse those addresses, nibble-unmaps the second mapping, and fully unmaps the first. Optional huge-page tests run only if the macros are enabled. On success it prints `PASS`.

## Dependencies
The active test depends on `mmap()`, `munmap()`, `getpagesize()`, `random()`, `/proc/<pid>/maps`, and shelling out to `/bin/cat` only on failure. Optional blocks depend on `MAP_HUGETLB` or SysV shared memory huge pages.

## Integration points
The test targets Valgrind's address-space manager, especially reuse of freed mappings and handling of fragmented/unmapped subranges. The optional huge-page code documents extra integration scenarios without enabling them by default.

## Risks
Address reuse expectations can be sensitive to kernel ASLR, surrounding mappings, or Valgrind reservations. `nibblemap()` does not check each `munmap()` result, so failures may surface indirectly in later address comparisons.

## Test/build signals
Build requires the local `tests/sys_mman.h`. Runtime success prints `PASS`; failures print address mismatches and dump process maps before exiting nonzero.
