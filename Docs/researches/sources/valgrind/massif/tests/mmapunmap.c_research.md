# Research: sources/valgrind/massif/tests/mmapunmap.c

## Purpose
This fixture tests Massif page-level accounting for a large anonymous mapping and unmapping.

## Important APIs and Data Structures
- Uses `mmap` and `munmap` through `tests/sys_mman.h`.
- Function `f` maps an 80 MB anonymous private region.

## Control Flow
- `main` maps 80 MB by calling `f`.
- It immediately unmaps the same range and exits.

## Dependencies
- Depends on mmap/munmap support and test mmap compatibility headers.
- Expected behavior likely uses Massif `--pages-as-heap=yes`.

## Integration Points
- Exercises Massif callbacks `ms_new_mem_mmap` and `ms_die_mem_munmap`, plus page block recording/unrecording.

## Risks
- Mapping failure is not checked; a failed mapping would pass an invalid pointer to `munmap`.
- Page size and platform mapping behavior influence expected page counts.

## Test/Build Signals
- Passing Massif output shows the large mapping as page-heap growth followed by unmap shrinkage.
