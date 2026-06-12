# Research: sources/valgrind/massif/tests/one.c

## Purpose
This fixture tests Massif accounting for a single tiny allocation.

## Important APIs and Data Structures
- Uses `malloc(1)`.

## Control Flow
- `main` allocates one byte and leaks it.

## Dependencies
- Depends only on libc allocation.
- Expected files account for different `VG_MIN_MALLOC_SZB` values.

## Integration Points
- Exercises Massif heap requested-byte and slop/admin-byte accounting at the allocator minimum size.

## Risks
- Minimum allocation size differs across platforms, so expected output has variants.
- A one-byte allocation maximizes sensitivity to slop accounting.

## Test/Build Signals
- Passing output matches either expected allocator-minimum variant.
