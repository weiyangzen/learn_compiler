# Research: sources/uclibc-ng/libc/string/metag/strcmp.S

## Purpose
Meta optimized `strcmp` with a fast 4-byte loop and byte slow path.

## Important APIs/Data Structures
Exports `_strcmp`, `libc_hidden_def(strcmp)`, `and strcoll alias; uses $Lstrcmp4_loop`, `$Lstrcmp4_end`, `and $Lstrcmp_slow`.

## Control Flow
If alignment permits, it compares words while checking for zero candidates; otherwise or on candidate difference it falls back to byte comparison and returns the byte difference.

## Dependencies
Depends on Meta assembler syntax and uClibc symbol macros; string routines include `<features.h>` where alias/feature behavior is needed.

## Integration Points
Provides the Meta architecture override for libc `strcmp` in the string directory.

## Risks
Risks include offset-specific unaligned reconstruction, direction handling for `memmove`, exact byte order during candidate-word resolution, and hidden alias consistency.

## Test/Build Signals
Build with the Meta assembler and run libc `strcmp` tests for all alignments, short/long ranges, NUL or match positions at each byte in a word, and aliases where defined.
