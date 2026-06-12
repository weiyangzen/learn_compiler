# Research: sources/newlib-cygwin/newlib/libc/machine/rx/strncmp.S

## Purpose
Implements RX `_strncmp`.

## Important APIs/data structures
Exports `_strncmp`; string pointers are in `r1`/`r2` and count in `r3`.

## Control flow
Fallback returns zero for count zero, compares bytewise until NUL, mismatch, or count exhaustion, then returns unsigned byte difference. Optimized path uses `scmpu` with the provided count and condition-code based result.

## Dependencies
Depends on RX string compare instruction unless disabled.

## Integration points
Provides libc `strncmp` for RX.

## Risks
As with `strcmp`, optimized result magnitude may differ while preserving sign. Count handling must avoid reading past the requested limit.

## Test/build signals
Tests should cover zero count, equal prefixes, mismatches at each position, embedded NULs, high-bit bytes, and both modes.
