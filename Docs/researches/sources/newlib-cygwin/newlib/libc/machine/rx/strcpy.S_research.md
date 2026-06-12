# Research: sources/newlib-cygwin/newlib/libc/machine/rx/strcpy.S

## Purpose
Implements RX `_strcpy`.

## Important APIs/data structures
Exports `_strcpy`; destination is `r1`, source is `r2`, and return is original destination.

## Control flow
Fallback copies bytewise until NUL while preserving destination in `r4`. Optimized path uses `smovu` with an effectively unlimited count and restores the original destination.

## Dependencies
Depends on RX string instructions unless disabled.

## Integration points
Provides libc `strcpy` for RX.

## Risks
The optimized path uses `-1` as a practical unbounded count. Standard `strcpy` overlap and buffer-size risks remain.

## Test/build signals
Tests should cover empty strings, long strings, unaligned addresses, return value, and both instruction modes.
