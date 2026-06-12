# Research: sources/valgrind/memcheck/tests/origin4-many.c

## Purpose
Tests how Memcheck chooses and reports origins when expressions combine many independent undefined values.

## Important APIs/data structures
Uses eight separate heap allocations, volatile pointers, uninitialized integer loads, global accumulators `x` and `y`, and macro `P`.

## Control flow
Loads eight independent undefined integers, uses increasingly large sums of them in eight conditional expressions, then accumulates similar sums into `y` and returns `y & 1`.

## Dependencies
Depends only on standard allocation and compiler behavior that preserves the separate undefined loads.

## Integration points
Targets Memcheck origin-tag merging logic, where combined undefined sources are expected to resolve to a selected origin.

## Risks
The comments note expected attribution to the last allocation in combined expressions due to max-like origin tag merging. Allocations are leaked intentionally.

## Test/build signals
Memcheck should emit uninitialized-value errors for the conditionals and one exit-value-related error for `y`, with origin attribution reflecting merged undefined sources.
