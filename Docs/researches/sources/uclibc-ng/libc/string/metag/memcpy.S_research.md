# Research: sources/uclibc-ng/libc/string/metag/memcpy.S

## Purpose
Meta optimized `memcpy` with separate byte, aligned word, and unaligned-source copy paths.

## Important APIs/Data Structures
Exports `_memcpy`; labels distinguish byte copy, destination alignment, aligned copy, and source-offset-specific unaligned loops.

## Control Flow
Short copies use byte loops. Longer copies align destination, then either copy aligned words directly or reconstruct unaligned words from adjacent loads before tail bytes.

## Dependencies
Depends on Meta assembler syntax and uClibc symbol macros; string routines include `<features.h>` where alias/feature behavior is needed.

## Integration Points
Provides the Meta architecture override for libc `memcpy` in the string directory.

## Risks
Risks include offset-specific unaligned reconstruction, direction handling for `memmove`, exact byte order during candidate-word resolution, and hidden alias consistency.

## Test/Build Signals
Build with the Meta assembler and run libc `memcpy` tests for all alignments, short/long ranges, NUL or match positions at each byte in a word, and aliases where defined.
