# Research: sources/newlib-cygwin/newlib/libc/machine/ft32/strcmp.S

## Purpose
Implements FT32 `strcmp` as a thin wrapper around the architecture string-compare instruction.

## Important APIs/Data Structures
Exports `strcmp`; `$r0` is both first string pointer and result, `$r1` is the second string pointer.

## Control Flow
The function executes `strcmp.b $r0,$r0,$r1` and returns.

## Dependencies
Depends on FT32 `strcmp.b` instruction semantics matching C `strcmp` signed result expectations.

## Integration Points
Built by FT32 `Makefile.inc` as the libc `strcmp` override.

## Risks
All behavior is delegated to the instruction, so risks are instruction semantics for unsigned bytes, NUL termination, and return magnitude/sign conventions.

## Test/Build Signals
Run standard `strcmp` tests with equal strings, prefixes, high-bit bytes, and mismatches at multiple offsets.
