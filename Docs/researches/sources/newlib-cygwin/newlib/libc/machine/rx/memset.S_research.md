# Research: sources/newlib-cygwin/newlib/libc/machine/rx/memset.S

## Purpose
Implements RX `_memset`.

## Important APIs/data structures
Exports `_memset`; uses `sstr.b` after saving the original destination in `r4`.

## Control flow
The routine saves `r1`, runs the RX string-store byte instruction to fill memory, restores the original destination to `r1`, and returns.

## Dependencies
Depends on RX `sstr.b` instruction and ABI argument registers.

## Integration points
Provides libc `memset` for RX builds.

## Risks
Unlike other RX files, there is no fallback for `__RX_DISALLOW_STRING_INSNS__`; environments forbidding string instructions need review.

## Test/build signals
Tests should cover zero length, small/large fills, high-bit fill byte, unaligned destination, and return value.
