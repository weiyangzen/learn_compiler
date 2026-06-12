# Research: sources/newlib-cygwin/newlib/libc/stdlib/lrand48.c

## Purpose

`lrand48.c` exposes the nonnegative long result variant of the global 48-bit linear congruential generator.

## Important APIs/Data Structures

- `_lrand48_r(struct _reent *r, long *result)` is the reentrant worker.
- `lrand48(void)` is the public wrapper.

## Control Flow

The reentrant function advances the rand48 state stored in the reentrancy object and extracts a nonnegative long result. The public wrapper delegates through `_REENT`.

## Dependencies

`rand48.h` supplies state, constants, and shared generator helpers.

## Integration Points

`lrand48()` shares global rand48 state with `srand48`, `seed48`, `lcong48`, `drand48`, and `mrand48` in the same reentrancy context.

## Risks

- Global-state calls are sequence-sensitive and not independently thread-safe.
- The result range depends on the width and signedness assumptions in the shared rand48 helper.

## Test/Build Signals

Tests should compare known sequences after `srand48`/`lcong48`, verify nonnegative results, and confirm independent `_lrand48_r` sequences for distinct reentrancy objects.
