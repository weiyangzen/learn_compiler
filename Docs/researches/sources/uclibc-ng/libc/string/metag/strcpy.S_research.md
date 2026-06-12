# Research: sources/uclibc-ng/libc/string/metag/strcpy.S

## Purpose
Meta optimized `strcpy`, using 8-byte and word loops with zero detection.

## Important APIs/Data Structures
Exports `_strcpy` and hidden `strcpy`; uses labels for 8-byte loop, word loop, null-found resolution, and byte loop.

## Control Flow
Copies byte prefixes as needed, then larger aligned chunks while no NUL is detected, finally resolves and stores through the terminating zero.

## Dependencies
Depends on Meta assembler syntax and uClibc symbol macros; string routines include `<features.h>` where alias/feature behavior is needed.

## Integration Points
Provides the Meta architecture override for libc `strcpy` in the string directory.

## Risks
Risks include offset-specific unaligned reconstruction, direction handling for `memmove`, exact byte order during candidate-word resolution, and hidden alias consistency.

## Test/Build Signals
Build with the Meta assembler and run libc `strcpy` tests for all alignments, short/long ranges, NUL or match positions at each byte in a word, and aliases where defined.
