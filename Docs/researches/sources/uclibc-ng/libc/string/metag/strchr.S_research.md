# Research: sources/uclibc-ng/libc/string/metag/strchr.S

## Purpose
Meta optimized `strchr` with 64-bit alignment and parallel NUL/character detection.

## Important APIs/Data Structures
Exports `_strchr`; uses feature header, 64-bit aligned word checks, labels for null-in-word and char-in-word resolution, plus `index` alias.

## Control Flow
It aligns the input, scans 8 bytes at a time for either target character or NUL, resolves candidate bytes in order, and returns match or NULL.

## Dependencies
Depends on Meta assembler syntax and uClibc symbol macros; string routines include `<features.h>` where alias/feature behavior is needed.

## Integration Points
Provides the Meta architecture override for libc `strchr` in the string directory.

## Risks
Risks include offset-specific unaligned reconstruction, direction handling for `memmove`, exact byte order during candidate-word resolution, and hidden alias consistency.

## Test/Build Signals
Build with the Meta assembler and run libc `strchr` tests for all alignments, short/long ranges, NUL or match positions at each byte in a word, and aliases where defined.
