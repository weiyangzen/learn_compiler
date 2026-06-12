# Research: sources/newlib-cygwin/newlib/libc/stdlib/jrand48.c

## Purpose

`jrand48.c` exposes the signed 32-bit result variant of the 48-bit linear congruential generator using caller-supplied state.

## Important APIs/Data Structures

- `_jrand48_r(struct _reent *r, unsigned short xseed[3], long *result)` is the reentrant worker.
- `jrand48(unsigned short xseed[3])` is the public wrapper when global APIs are enabled.

## Control Flow

`_jrand48_r()` calls the shared rand48 iteration with the supplied three-word seed and requests a signed long result. The public wrapper delegates through `_REENT` and returns the computed value.

## Dependencies

`rand48.h` supplies state layout, `_REENT_RAND48` storage, and the shared `_dorand48`/result extraction helpers.

## Integration Points

This function is part of the `drand48`/`erand48`/`lrand48`/`mrand48`/`jrand48` family. Unlike `mrand48`, the seed array is supplied by the caller, so it integrates with external seed state.

## Risks

- The seed array is mutated in place and must contain three `unsigned short` elements.
- Result width depends on `long` and the rand48 helper contract.
- Thread-safety depends on using separate seed arrays or the reentrant interface.

## Test/Build Signals

Tests should compare deterministic sequences against known rand48 vectors, verify seed mutation, and confirm signed result behavior near the high bit.
