# Research: sources/newlib-cygwin/newlib/libc/machine/hppa/memcpy.S

## Purpose
Implements HPPA `memcpy` with aligned word/quad loops and unaligned shifted-copy handling.

## Important APIs/Data Structures
Exports `memcpy`. Important state includes destination/source/count registers, low-bit alignment fields, temporary words, and the shift amount register for `vshd`.

## Control Flow
The routine returns immediately for nonpositive count, uses byte loop for small copies, aligns destination/source where possible, copies 16-byte chunks and 4-byte subchunks for aligned cases, handles unaligned sources with `vshd`, and finishes with byte/back-porch stores.

## Dependencies
Depends on `DEFS.h`, HPPA load/store-bytes instructions (`stbys`), `vshd`, `sar`, and delay-slot/nullification behavior.

## Integration Points
Built by HPPA `Makefile.inc` as the libc `memcpy` implementation.

## Risks
Risks include `memcpy` overlap assumptions, final partial-word store correctness, source reads past range in the back porch, and shift-control register side effects.

## Test/Build Signals
Tests should cover zero/small/large lengths, all source and destination alignments, exact 4/16-byte boundaries, and returned destination pointer. Overlap should be validated separately through `memmove` if present.
