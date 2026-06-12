# Research: sources/newlib-cygwin/newlib/libc/stdlib/rand.c

## Purpose
Implements ANSI `rand` and `srand` using Newlib reentrant state. The generator is a 64-bit linear congruential sequence returning high bits masked to `RAND_MAX`.

## Important APIs/Data Structures
Exports `srand(unsigned int)` and `rand(void)` unless `_REENT_ONLY`. Uses `_REENT_RAND_NEXT(reent)` as the per-reent or thread-local generator state.

## Control Flow
`srand` checks rand state storage and assigns the seed. `rand` checks storage, advances `next = next * 6364136223846793005 + 1`, then returns `(next >> 32) & RAND_MAX`.

## Dependencies
Includes `<stdlib.h>` and `<reent.h>`. `_REENT_THREAD_LOCAL` may define `_tls_rand_next`.

## Integration Points
Shares `_REENT_RAND_NEXT` with `random.c`, so `rand/srand` and `random/srandom` use the same state and algorithm in this implementation.

## Risks
The documentation notes `rand`/`srand` are unsafe for multi-threaded applications. Sequence output is implementation-specific, and shared state with `random` may surprise callers.

## Test/Build Signals
Sequence regression tests should fix known values after `srand`. Build checks should cover `_REENT_ONLY` and `_REENT_THREAD_LOCAL` configurations.
