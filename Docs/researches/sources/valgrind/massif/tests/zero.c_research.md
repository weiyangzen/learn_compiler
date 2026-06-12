# Research: sources/valgrind/massif/tests/zero.c

## Purpose
This fixture tests Massif handling of repeated zero-size allocations.

## Important APIs and Data Structures
- Uses `malloc(0)` and `free`.

## Control Flow
- `main` calls `free(malloc(0))` ten times.
- It exits without retaining live allocations.

## Dependencies
- Depends on libc behavior for zero-size malloc through Valgrind replacement malloc.
- Expected files include separate zero-allocation test variants.

## Integration Points
- Exercises Massif allocation accounting for requested size zero, slop/admin handling, and snapshot/output paths that could divide by total requested bytes.

## Risks
- `malloc(0)` behavior differs between allocators; Massif must handle both null and non-null returns cleanly.
- Zero requested size can expose divide-by-zero or empty-tree bugs.

## Test/Build Signals
- Passing output shows no crash and stable accounting for zero-size allocation/free cycles.
