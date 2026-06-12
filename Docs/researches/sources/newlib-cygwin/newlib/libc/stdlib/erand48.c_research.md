# Research: sources/newlib-cygwin/newlib/libc/stdlib/erand48.c

## Purpose
`erand48.c` advances a caller-supplied 48-bit rand48 seed and converts it to a double in the range `[0,1)`.

## Important APIs/Data Structures
`_erand48_r(struct _reent *, unsigned short xseed[3])` and optional `erand48(unsigned short xseed[3])` are exported.

## Control Flow
The function updates the three-word seed with `__dorand48`, then forms the result as `xseed[0] * 2^-48 + xseed[1] * 2^-32 + xseed[2] * 2^-16` using `ldexp`.

## Dependencies
It depends on `rand48.h`, `__dorand48`, `ldexp`, `_REENT`, and `_REENT_ONLY`.

## Integration Points
`drand48.c` delegates to `_erand48_r` using the reentrancy object's default seed, while callers can use `erand48` with explicit seed arrays.

## Risks
The function mutates the caller-provided seed. It is deterministic and not cryptographic. Correct word ordering is required for compatibility with rand48 sequences.

## Test/Build Signals
Tests should cover known rand48 sequences, explicit seed mutation, result range, and consistency with `drand48` when using the same seed state.
