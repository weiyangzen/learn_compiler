# Research: sources/newlib-cygwin/newlib/libc/machine/rx/strcmp.S

## Purpose
Implements RX `_strcmp`.

## Important APIs/data structures
Exports `_strcmp`; arguments are strings in `r1` and `r2`, return is comparison result in `r1`.

## Control flow
Fallback loops bytewise until a NUL or mismatch and returns unsigned byte difference. Optimized path uses `scmpu` and condition-code helpers to produce negative, zero, or positive results.

## Dependencies
Depends on RX string compare instruction unless `__RX_DISALLOW_STRING_INSNS__` is set.

## Integration points
Provides libc `strcmp` for RX builds.

## Risks
The optimized path returns sign rather than exact byte subtraction, which is allowed by C but may differ from fallback magnitude.

## Test/build signals
Tests should cover equal strings, prefix relations, high-bit bytes, empty strings, and both implementation modes.
