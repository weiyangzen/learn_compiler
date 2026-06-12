# Research: sources/newlib-cygwin/newlib/libc/machine/rx/strcat.S

## Purpose
Implements RX `_strcat`.

## Important APIs/data structures
Exports `_strcat`; destination is in `r1`, source in `r2`, return is original destination.

## Control flow
Fallback finds destination NUL byte bytewise, then copies source through its NUL. Optimized path uses `suntil.b` to find the end and `smovu` to copy source, restoring the original destination before return.

## Dependencies
Depends on RX string instructions unless disabled.

## Integration points
Provides libc `strcat` for RX.

## Risks
Standard `strcat` requires enough destination space and non-overlap; assembly does no checks.

## Test/build signals
Tests should cover empty source, empty destination, normal append, return value, and both instruction modes.
