# Research: sources/newlib-cygwin/newlib/libc/stdlib/lcong48.c

## Purpose

`lcong48.c` configures the global rand48 generator's seed and linear-congruential parameters.

## Important APIs/Data Structures

- `_lcong48_r(struct _reent *r, unsigned short p[7])` sets reentrant rand48 state from a seven-word parameter array.
- `lcong48(unsigned short p[7])` is the public wrapper.

## Control Flow

The reentrant function copies three seed words plus multiplier/addend parameters from the caller array into the rand48 state and marks the state as initialized. The public function delegates using `_REENT`.

## Dependencies

`rand48.h` supplies the rand48 state structure and constants.

## Integration Points

The configured state is consumed by `drand48`, `lrand48`, `mrand48`, and related global-state functions. It does not affect caller-supplied seed variants such as `jrand48` except through shared helper definitions.

## Risks

- The caller must provide seven valid `unsigned short` words.
- Changing generator parameters can make sequences nonstandard and affect all subsequent global rand48 calls in the same reentrancy context.
- Concurrent global rand48 use needs external synchronization or reentrant state separation.

## Test/Build Signals

Tests should verify that a known parameter array changes subsequent sequences, that all seven words are consumed in the documented order, and that `_lcong48_r` keeps separate reent contexts independent.
