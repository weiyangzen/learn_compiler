# Research: sources/newlib-cygwin/newlib/libc/machine/rx/mempcpy.S

## Purpose
Implements RX `_mempcpy`.

## Important APIs/data structures
Exports `_mempcpy`; arguments are destination in `r1`, source in `r2`, count in `r3`. Return is the destination advanced past copied bytes.

## Control flow
The fallback path copies bytes and increments `r1`, naturally returning `dest + count`. The optimized path uses `smovf`, which leaves `r1` advanced.

## Dependencies
Depends on RX `smovf` unless string instructions are disabled.

## Integration points
Provides GNU `mempcpy` for RX libc builds.

## Risks
The return pointer contract is different from `memcpy`; preserving the advanced destination is required.

## Test/build signals
Tests should verify copied data and returned end pointer for zero, small, and large counts in both build modes.
