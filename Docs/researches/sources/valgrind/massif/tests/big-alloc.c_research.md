# Research: sources/valgrind/massif/tests/big-alloc.c

## Purpose
This fixture checks Massif behavior for large allocations and guards against threshold arithmetic overflow in percentage calculations.

## Important APIs and Data Structures
- Uses `malloc`.
- The allocation size is `10 * 1024 * 1024`, repeated ten times.

## Control Flow
- `main` loops ten times and leaks each 10 MB allocation.
- The total requested heap reaches about 100 MB.

## Dependencies
- Depends only on libc allocation.
- Expected output has platform variants for architectures whose allocator/page behavior changes reported totals.

## Integration Points
- Exercises Massif's size accounting, threshold filtering, graph scaling, and use of wide integer arithmetic in output calculations.

## Risks
- Systems with constrained memory or different overcommit behavior could fail or alter allocation behavior.
- Percentage code must not multiply large byte counts in a narrow integer type.

## Test/Build Signals
- Passing output shows correct attribution and percentages for large live heap totals without overflow artifacts.
