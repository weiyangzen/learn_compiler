# Research: sources/newlib-cygwin/newlib/libc/stdlib/rand_r.c

## Purpose
Implements the thread-safe `rand_r` API using the Park-Miller "Minimal Standard" generator with Schrage's overflow-avoiding arithmetic.

## Important APIs/Data Structures
Exports `rand_r(unsigned int *seed)`. The caller owns all generator state through the pointed-to seed.

## Control Flow
The function maps seed zero to `0x12345987`, computes `k = seed / 127773`, advances `s = 16807 * (s - k * 127773) - 2836 * k`, fixes negative results by adding `2147483647`, writes back the seed, and returns `s & RAND_MAX`.

## Dependencies
Includes `<stdlib.h>` for `RAND_MAX`.

## Integration Points
Independent from `rand.c`'s `_REENT_RAND_NEXT` state. It is the recommended alternative in this source's documentation for multi-threaded callers.

## Risks
The seed pointer must be valid. The algorithm is deterministic and not suitable for cryptographic randomness.

## Test/Build Signals
Tests should include the zero-seed substitution, known Park-Miller sequence values, seed write-back, and `RAND_MAX` masking behavior.
