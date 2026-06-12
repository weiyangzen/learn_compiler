# Research: sources/valgrind/none/tests/linux/mremap2.c

## Purpose
This larger `mremap()` exerciser explores combinations of `MREMAP_MAYMOVE`, `MREMAP_FIXED`, target feasibility, and new mapping sizes in a controlled 200-page working area. It is meant to give Valgrind's remap path broad coverage rather than assert exact kernel placement.

## Important APIs/data structures
Global pointers `workingarea`, `try_dst`, `dst`, `src`, and `dst_impossible` describe source and destination regions. Helpers `mapanon_fixed()`, `unmap_and_check()`, `setup()`, `show()`, and `identify()` manage fixed mappings and output. The test uses raw `syscall(__NR_mremap, ...)` with a destination argument.

## Control flow
`main()` computes `PAGE`, initializes an impossible destination near a stack local, and loops over may-move, fixed, six target sizes, and possible/impossible destination choices. For each combination, `setup()` recreates a layout with mapped pre/source/post areas and free space, then the raw `mremap` syscall is issued. `show()` prints a 200-character map sketch after each attempt.

## Dependencies
The test depends on Linux `mmap`, `munmap`, `mprotect`, raw `mremap`, `sysconf(_SC_PAGESIZE)`, and page-granular `MAP_FIXED` behavior. It uses `assert()` heavily.

## Integration points
This is a stress integration test for Valgrind's segment table after complex remap attempts. The `show()` pass uses `mprotect()` over every page, exercising the resulting map state even though it prints stable dots instead of variable protection results.

## Risks
The setup intentionally unmaps and remaps fixed addresses; if the initial 200-page reservation fails or collides with unexpected mappings, assertions can abort. The printed address values are intentionally not the primary oracle.

## Test/build signals
Build requires GNU/Linux mapping and syscall headers. Runtime success prints the combination matrix and dot grids without crashes or failed assertions.
