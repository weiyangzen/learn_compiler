# Research: sources/valgrind/none/tests/solaris/coredump_many_segments.c

## Purpose
Stress-tests Solaris Valgrind core dump generation when the process has more than 0xffff program-header segments, forcing ELF extended numbering in the generated core.

## Important APIs/Data Structures
`range_t` models free virtual address ranges; `prmap_t` entries from `/proc/self/map` describe existing mappings; `mmap`, `MAP_NORESERVE`, `MAP_FIXED`, `sysconf`, `open`, `read`, and `close` drive address-space discovery and segment creation.

## Control Flow
`main` reads the page size, builds a free-range list, verifies enough sparse address space, maps `SEGMENTS` one-page dirty mappings at every other page, prints progress, then deliberately writes through a null pointer to trigger a core dump.

## Dependencies
Solaris `/proc/self/map`, `<sys/procfs.h>`, anonymous private mappings, and Valgrind core dump support are required. The test assumes `VG_N_SEGMENTS` is high enough for roughly 65537 extra mappings.

## Integration Points
This integrates with Solaris post-core validation using external tools such as `elfdump` or mdb-oriented harness checks. It exercises Valgrind address-space bookkeeping, segment coalescing behavior, and ELF core writer limits.

## Risks
The test is sensitive to available virtual address space, platform page size, mapping coalescing, and 32-bit address-space exhaustion. `MAP_FIXED` can overwrite mappings if the free-range scan is wrong, so the range calculation is the main correctness risk.

## Test/Build Signals
Successful build requires Solaris procfs headers. Runtime success is a crash that produces a core whose ELF header reports extended program-header count rather than truncating at 16 bits.
