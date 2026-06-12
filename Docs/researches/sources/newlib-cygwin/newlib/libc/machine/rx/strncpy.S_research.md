# Research: sources/newlib-cygwin/newlib/libc/machine/rx/strncpy.S

## Purpose
Implements RX `_strncpy`.

## Important APIs/data structures
Exports `_strncpy`; destination in `r1`, source in `r2`, count in `r3`.

## Control flow
Fallback copies until count expires or a NUL is copied, then pads remaining bytes with NUL. Optimized path uses `smovu`, then fills the remaining count with zeros via `sstr.b` if the source ended early.

## Dependencies
Depends on RX string instructions unless disabled.

## Integration points
Provides libc `strncpy` for RX.

## Risks
Padding calculation after `smovu` is subtle and must not overrun. Standard `strncpy` may leave the destination unterminated when source is long.

## Test/build signals
Tests should cover zero count, exact count, source shorter than count with padding, source longer than count, and both instruction modes.
