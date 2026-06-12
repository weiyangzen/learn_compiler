# Research: sources/valgrind/massif/tests/long-time.c

## Purpose
This fixture tests Massif `--time-unit=B` behavior when cumulative allocation/deallocation bytes exceed 32-bit range.

## Important APIs and Data Structures
- Uses `malloc` and `free`.
- Allocates blocks of 800 KB, 1100 KB, 1200 KB, and 900 KB in each iteration.

## Control Flow
- `main` loops 1500 times.
- Each iteration performs uneven allocate/free operations and returns to zero live heap before continuing.
- The cumulative byte-time value reaches about 6,000,000,000.

## Dependencies
- Depends only on libc allocation.
- Requires enough runtime memory behavior to repeatedly allocate megabyte-scale blocks.

## Integration Points
- Exercises `total_allocs_deallocs_szB`, `get_time` for `TimeB`, snapshot printing with large time values, and zero-sized detailed snapshots.

## Risks
- Narrow integer use in time or formatting would overflow.
- Runtime can be slower or memory-pressure-sensitive on constrained systems.

## Test/Build Signals
- Passing output shows byte time values beyond 32-bit range and includes expected zero-live-heap snapshots.
