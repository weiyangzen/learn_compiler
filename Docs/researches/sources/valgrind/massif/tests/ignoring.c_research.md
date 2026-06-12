# Research: sources/valgrind/massif/tests/ignoring.c

## Purpose
This fixture tests snapshot culling when uncullable snapshots, especially the peak snapshot, sit close together.

## Important APIs and Data Structures
- Uses `malloc` and `free`.
- The loop allocates and frees short-lived 256-byte blocks.

## Control Flow
- `main` creates an early 1024-byte peak and frees it.
- It allocates a 512-byte baseline block.
- It then performs 350 allocations below the peak, each immediately freed.

## Dependencies
- Depends only on libc allocation.
- Expected output depends on Massif culling configuration from the `.vgtest`.

## Integration Points
- Targets `cull_snapshots`, especially the logic that ignores intervals between two uncullable snapshots when choosing the next minimum interval.

## Risks
- If culling considers peak/first/last intervals incorrectly, later snapshots can cluster too tightly.
- Allocation sizes intentionally remain below the peak; changing them can create new peaks and invalidate the scenario.

## Test/Build Signals
- Passing output shows a smoothly distributed post-peak snapshot series rather than a second-half cluster.
