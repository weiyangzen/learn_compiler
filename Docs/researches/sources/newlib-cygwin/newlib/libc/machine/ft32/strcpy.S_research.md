# Research: sources/newlib-cygwin/newlib/libc/machine/ft32/strcpy.S

## Purpose
Implements FT32 `strcpy` using the architecture `stpcpy.b` instruction.

## Important APIs/Data Structures
Exports `strcpy`. It copies the original destination from `$r0` to `$r5`, then invokes `stpcpy.b $r5,$r1` and returns.

## Control Flow
The destination copy preserves the required `strcpy` return value while `stpcpy.b` performs the NUL-terminated copy and advances `$r5` internally.

## Dependencies
Depends on FT32 `stpcpy.b` instruction and calling convention allowing `$r5` as a temporary.

## Integration Points
Built by FT32 `Makefile.inc` as the libc `strcpy` override.

## Risks
Risks include whether `$r5` is caller- or callee-saved under FT32 ABI and whether `stpcpy.b` exactly copies through the terminating NUL.

## Test/Build Signals
Tests should cover empty strings, unaligned buffers if relevant, long strings, and returned pointer equality to the original destination.
