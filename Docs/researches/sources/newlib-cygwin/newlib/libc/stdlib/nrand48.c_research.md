# Research: sources/newlib-cygwin/newlib/libc/stdlib/nrand48.c

## Purpose
Implements the reentrant and public `nrand48` entry points for the rand48 family. It advances a caller-supplied 48-bit seed and returns a non-negative 31-bit `long`.

## Important APIs/Data Structures
Exports `_nrand48_r(struct _reent *, unsigned short[3])` and, unless `_REENT_ONLY` is set, `nrand48(unsigned short[3])`. The seed is the three-element `unsigned short` array used by all user-seeded rand48 APIs.

## Control Flow
`_nrand48_r` calls `__dorand48` to mutate `xseed`, then combines the high seed words into `(xseed[2] << 15) + (xseed[1] >> 1)`. The public wrapper passes `_REENT`.

## Dependencies
Includes `rand48.h`, which maps rand48 state through `_reent` and declares `__dorand48`.

## Integration Points
Shares multiplier/addend state with `rand48.c`, `seed48.c`, and `srand48.c`. It is the user-buffered counterpart to `lrand48`.

## Risks
The function mutates the caller's seed buffer. Sequence compatibility depends on the exact 48-bit state layout and on `unsigned long` being wide enough for the shifts used here.

## Test/Build Signals
Builds only the public symbol when `_REENT_ONLY` is not defined. Useful checks compare known rand48 sequences and verify that only the supplied `xseed` changes.
