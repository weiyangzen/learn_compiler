# Research: sources/valgrind/massif/tests/culling2.c

## Purpose
This fixture stresses Massif snapshot culling with steadily increasing allocation sizes.

## Important APIs and Data Structures
- Uses `malloc`.
- The allocation size is `400 * i`, which remains divisible by 16.

## Control Flow
- `main` loops 200 times and leaks each allocation.
- Later snapshots represent much larger heap changes than earlier ones.

## Dependencies
- Depends only on libc allocation.
- Harness settings determine Massif snapshot limits and expected output.

## Integration Points
- Tests how culling preserves time distribution when memory growth is not uniform in bytes.

## Risks
- Integer sizes are small enough here, but changing loop bounds could create much larger allocation pressure.
- Expected output is sensitive to Massif's time unit and culling interval calculation.

## Test/Build Signals
- Passing output indicates retained snapshots remain reasonably distributed and accounting has no slop bytes.
