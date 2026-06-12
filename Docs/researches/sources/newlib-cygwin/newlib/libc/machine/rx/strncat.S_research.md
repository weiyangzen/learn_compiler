# Research: sources/newlib-cygwin/newlib/libc/machine/rx/strncat.S

## Purpose
Implements RX `_strncat`.

## Important APIs/data structures
Exports `_strncat`; destination in `r1`, source in `r2`, maximum count in `r3`.

## Control flow
Fallback returns immediately for zero count, finds destination NUL, copies up to count or source NUL, and ensures termination when needed. Optimized path uses `suntil.b` and `smovu`, then checks whether a NUL was copied and appends one if not.

## Dependencies
Depends on RX string instructions unless disabled.

## Integration points
Provides libc `strncat` for RX.

## Risks
Destination capacity is unchecked. The optimized post-copy NUL detection must distinguish copying exactly count bytes without source termination.

## Test/build signals
Tests should cover zero count, source shorter than count, source longer than count, empty destination/source, and both instruction modes.
