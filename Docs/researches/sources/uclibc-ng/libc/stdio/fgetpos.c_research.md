# Research: sources/uclibc-ng/libc/stdio/fgetpos.c

## Purpose
Implements `fgetpos` using the active tell function and optional multibyte state capture.

## Important APIs/Data Structures
`fgetpos(FILE *stream, fpos_t *pos)` calls `FTELL` (`ftell` or `ftello64` in included variants), stores `__pos`, and when mbstate exists copies stream conversion state and pending ungot width.

## Control Flow
With mbstate, it locks the stream around tell and state copy; otherwise it simply stores the tell result and returns success/failure.

## Dependencies
Depends on `_stdio.h`, `FTELL`, and optional mbstate macros.

## Integration Points
Used by public file positioning APIs; `fgetpos64.c` reuses this source with large-file macro substitutions.

## Risks
Position correctness depends on `ftell` already incorporating buffer corrections; mbstate copy must match later `fsetpos` expectations.

## Test/Build Signals
Tests should cover normal files, wide streams with partial multibyte state, failures on nonseekable streams, and large-file variants.
