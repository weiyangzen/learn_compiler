# Research: sources/newlib-cygwin/newlib/libc/machine/rx/strlen.S

## Purpose
Implements RX `_strlen`.

## Important APIs/data structures
Exports `_strlen`; input pointer is in `r1`, length returned in `r1`.

## Control flow
Fallback scans bytewise until NUL and subtracts the start pointer. Optimized path saves start, handles a null pointer by returning zero, then uses `suntil.b` to find NUL and subtracts.

## Dependencies
Depends on RX string search instruction unless disabled.

## Integration points
Provides libc `strlen` for RX.

## Risks
The null-pointer behavior in optimized path is nonstandard but present. String instruction prefetch concerns apply in memory-mapped contexts.

## Test/build signals
Tests should cover empty strings, varied lengths, null pointer if the ABI expects this extension, and both modes.
