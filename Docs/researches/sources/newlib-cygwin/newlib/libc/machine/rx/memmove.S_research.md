# Research: sources/newlib-cygwin/newlib/libc/machine/rx/memmove.S

## Purpose
Implements RX `_memmove` with overlap-safe copying.

## Important APIs/data structures
Exports `_memmove`; `r1` destination, `r2` source, and `r3` count.

## Control flow
The code checks source and destination order. Forward copy uses byte loops or `smovf`; backward copy adjusts both pointers to the end and uses reverse byte loops or `smovb`.

## Dependencies
Depends on RX string instructions unless `__RX_DISALLOW_STRING_INSNS__` is defined.

## Integration points
Provides libc `memmove` for RX through `Makefile.inc`.

## Risks
Overlap direction detection and end-pointer adjustment must be exact. String instructions can prefetch invalid I/O space in some environments.

## Test/build signals
Tests should cover zero length, non-overlap, forward overlap, backward overlap, equal pointers, and both instruction modes.
