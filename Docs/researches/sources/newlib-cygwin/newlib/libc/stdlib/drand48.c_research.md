# Research: sources/newlib-cygwin/newlib/libc/stdlib/drand48.c

## Purpose
`drand48.c` implements the no-argument 48-bit linear-congruential random double API using the process reentrancy state.

## Important APIs/Data Structures
`_drand48_r(struct _reent *)` and optional `drand48(void)` are exported. They use `__rand48_seed` from the reentrancy rand48 state.

## Control Flow
`_drand48_r` ensures rand48 state exists with `_REENT_CHECK_RAND48` and returns `_erand48_r(r, __rand48_seed)`. The public wrapper passes `_REENT`.

## Dependencies
It depends on `rand48.h`, `_REENT_CHECK_RAND48`, `_erand48_r`, `__rand48_seed`, `_REENT`, and `_REENT_ONLY`.

## Integration Points
It is part of the rand48 family; `erand48.c` performs the actual state step and double construction.

## Risks
The API uses shared reentrancy seed state, so reproducibility depends on prior `srand48`/seed operations. It is not cryptographic.

## Test/Build Signals
Tests should check deterministic sequences after seeding and consistency between `drand48` and `_drand48_r` using the same state.
