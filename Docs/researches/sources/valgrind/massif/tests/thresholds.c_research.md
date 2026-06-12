# Research: sources/valgrind/massif/tests/thresholds.c

## Purpose
This fixture tests Massif and `ms_print` threshold handling for significant and insignificant tree nodes.

## Important APIs and Data Structures
- Uses `malloc`.
- Helper functions `my_malloc1`, `my_malloc2`, and `my_malloc3` create named attribution nodes.
- Functions `a7550` and `a450` create different subtree weights.

## Control Flow
- `main` calls `a7550`, `a450`, `my_malloc1(4000)`, a direct `malloc(16000)`, and `my_malloc3(400)`.
- The allocation distribution is designed so a 10% threshold hides all children in some subtrees and only some in others.

## Dependencies
- Depends only on libc allocation.
- Multiple `.vgtest` variants run with different Massif and `ms_print` threshold settings.

## Integration Points
- Exercises XTree threshold filtering, Massif output generation, and `ms_print` post-processing.

## Risks
- Small size changes alter percentage thresholds and expected tree structure.
- Direct allocations in `main` are intentional for testing child-connector formatting.

## Test/Build Signals
- Passing variants show correct significant-node arrows, insignificant aggregation, and threshold-specific output differences.
