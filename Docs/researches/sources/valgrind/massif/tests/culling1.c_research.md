# Research: sources/valgrind/massif/tests/culling1.c

## Purpose
This fixture stresses Massif's snapshot culling with many equal small allocations.

## Important APIs and Data Structures
- Uses `malloc`.
- A loop counter drives 200 fixed-size allocations.

## Control Flow
- `main` allocates 200 blocks of 16 bytes and leaks all of them.
- The high event count pushes Massif beyond its snapshot table limit in the associated test configuration.

## Dependencies
- Depends only on libc allocation.
- Expected behavior is controlled by culling-related `.vgtest` settings.

## Integration Points
- Exercises `maybe_take_snapshot` and `cull_snapshots` under uniformly spaced allocation growth.

## Risks
- The 16-byte size avoids slop; changing it would alter expected heap/admin proportions.
- If snapshot culling changes, graph density and retained snapshots will differ.

## Test/Build Signals
- Passing output should show a smooth retained snapshot distribution after culling rather than all early snapshots being preserved.
