# Research: sources/uclibc-ng/libc/string/metag/memmove.S

## Purpose
Meta optimized overlap-safe `memmove` with forward and backward engines.

## Important APIs/Data Structures
Exports `_memmove`; labels are split into backward (`$Lb...`) and forward (`$Lf...`) alignment and unaligned loops.

## Control Flow
It checks direction based on overlap, then uses the matching forward or backward path. Each direction has byte alignment, aligned word loops, source-offset-specific unaligned reconstruction, and tail handling.

## Dependencies
Depends on Meta assembler syntax and uClibc symbol macros; string routines include `<features.h>` where alias/feature behavior is needed.

## Integration Points
Provides the Meta architecture override for libc `memmove` in the string directory.

## Risks
Risks include offset-specific unaligned reconstruction, direction handling for `memmove`, exact byte order during candidate-word resolution, and hidden alias consistency.

## Test/Build Signals
Build with the Meta assembler and run libc `memmove` tests for all alignments, short/long ranges, NUL or match positions at each byte in a word, and aliases where defined.
