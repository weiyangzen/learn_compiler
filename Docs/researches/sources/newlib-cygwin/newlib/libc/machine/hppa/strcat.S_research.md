# Research: sources/newlib-cygwin/newlib/libc/machine/hppa/strcat.S

## Purpose
Implements HPPA `strcat` with optimized search for the end of the destination and alignment-aware copy from source.

## Important APIs/Data Structures
Exports `strcat`. Uses destination `arg0`, source `arg1`, return `ret0`, temporaries for words, masks, shifts, and the shift amount register.

## Control Flow
It first scans `s1` for its terminating NUL using word loads and `uxor,nbz`, accounting for initial alignment. It then copies `s2` to that point using aligned or shifted unaligned word paths, stops at the first NUL in the copied word, and stores the final partial word/terminator.

## Dependencies
Depends on `DEFS.h`, HPPA byte/word store instructions, `uxor,nbz` NUL detection, `vshd`, `mtctl`, and delay-slot semantics.

## Integration Points
Built by HPPA `Makefile.inc` as the libc `strcat` implementation.

## Risks
Risks include nonstandard early return when `s2` is NULL, destination capacity assumptions inherent to `strcat`, alignment masking, and correct final NUL storage in partial-word cases.

## Test/Build Signals
Tests should cover empty destination/source, unaligned destination/source, long appends, terminator in every byte lane, high-bit data before NUL, and returned pointer equality.
