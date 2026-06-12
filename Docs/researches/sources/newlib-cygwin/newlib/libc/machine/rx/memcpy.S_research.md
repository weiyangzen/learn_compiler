# Research: sources/newlib-cygwin/newlib/libc/machine/rx/memcpy.S

## Purpose
Implements RX `_memcpy`.

## Important APIs/data structures
Exports `_memcpy`; `r1` is destination/return, `r2` source, and `r3` count.

## Control flow
The fallback path copies bytes in a loop while preserving the original destination. The optimized path saves destination in `r4`, uses `smovf`, restores destination to `r1`, and returns.

## Dependencies
Depends on RX `smovf` unless `__RX_DISALLOW_STRING_INSNS__` is set.

## Integration points
Provides libc `memcpy` for RX builds.

## Risks
`memcpy` does not handle overlap. RX string instructions may prefetch outside valid memory, so the fallback is needed for some targets.

## Test/build signals
Tests should cover zero length, unaligned copies, small/large counts, return value, and disallow-string-instruction builds.
