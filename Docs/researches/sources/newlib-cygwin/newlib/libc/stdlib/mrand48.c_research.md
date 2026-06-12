# Research: sources/newlib-cygwin/newlib/libc/stdlib/mrand48.c

## Purpose

`mrand48.c` exposes the signed long result variant of the global rand48 generator.

## Important APIs/Data Structures

- `_mrand48_r(struct _reent *r, long *result)` is the reentrant worker.
- `mrand48(void)` is the public wrapper.

## Control Flow

The worker advances the rand48 state in the reentrancy object and extracts a signed long result. The public wrapper delegates through `_REENT`.

## Dependencies

`rand48.h` supplies state and shared generator routines.

## Integration Points

`mrand48()` shares state with other global rand48 APIs and is affected by `srand48`, `seed48`, and `lcong48`.

## Risks

- Sequence state is global to the reentrancy object and order-dependent.
- Signed result extraction must match the historical rand48 contract for the target `long` width.

## Test/Build Signals

Tests should compare known sequences, verify negative values can appear, check state changes after seeding/configuration, and isolate `_mrand48_r` contexts.
