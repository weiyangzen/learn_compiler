# Research: sources/uclibc-ng/libc/string/sh/strlen.S

## Purpose
SuperH optimized `strlen` using alignment setup and `cmp/str` word zero detection.

## Important APIs/Data Structures
Exports `strlen`; includes `<sysdep.h>` and `<endian.h>`; uses `r4` scan pointer and returns length in `r0`.

## Control Flow
It checks initial unaligned bytes, then loads words and uses `cmp/str` to detect any zero byte. Endian-specific byte ordering resolves the exact terminator byte and computes the length.

## Dependencies
Depends on SuperH assembler and endian configuration macros.

## Integration Points
Provides the base SH `strlen` architecture override.

## Risks
Endian-specific resolution and word reads near page boundaries are the main risks.

## Test/Build Signals
Build for little- and big-endian SH where supported; test alignments and terminator positions 0-3 within a word.
