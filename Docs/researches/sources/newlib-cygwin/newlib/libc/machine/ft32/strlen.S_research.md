# Research: sources/newlib-cygwin/newlib/libc/machine/ft32/strlen.S

## Purpose
Implements FT32 `strlen` as a wrapper around the architecture string-length instruction.

## Important APIs/Data Structures
Exports `strlen`; `$r0` is input pointer and result length.

## Control Flow
The body executes `strlen.b $r0,$r0` and returns.

## Dependencies
Depends entirely on the FT32 `strlen.b` instruction semantics.

## Integration Points
Built by FT32 `Makefile.inc` as the libc `strlen` override.

## Risks
Risks are delegated instruction behavior for NUL detection and very long strings; symbol duplication with `stpcmp.S` must be avoided.

## Test/Build Signals
Standard `strlen` tests for empty, short, long, and boundary strings should validate behavior.
