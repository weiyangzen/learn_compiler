# Research: sources/valgrind/tests/sys_mman.h

## Purpose
This test helper header normalizes memory-mapping behavior and provides a reliable unmapped page address for negative memory-access tests.

## Important APIs/Data Structures
Defines `MAP_ANONYMOUS` as `MAP_ANON` on Darwin and provides static unused function `get_unmapped_page()`.

## Control Flow
`get_unmapped_page` obtains the page size, asserts it is one of expected sizes, maps a private anonymous page, immediately unmaps it, and returns the now-unmapped address.

## Dependencies
Depends on `<sys/mman.h>`, `<unistd.h>`, `<assert.h>`, and OS macro `VGO_darwin`.

## Integration Points
Included by tests that need a known invalid address without assuming fixed virtual address layouts.

## Risks
The returned address could theoretically be reused by another mapping before use in multi-threaded or complex tests. The page-size assertion must be updated if supported platforms use other sizes.

## Test/Build Signals
Compilation validates macro portability; runtime tests validate mmap/munmap success and expected fault behavior.
