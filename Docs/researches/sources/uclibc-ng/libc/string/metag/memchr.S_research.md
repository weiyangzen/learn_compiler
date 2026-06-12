# Research: sources/uclibc-ng/libc/string/metag/memchr.S

## Purpose
Meta optimized `memchr` with unaligned prefix handling and aligned word scanning.

## Important APIs/Data Structures
Exports `_memchr` with `libc_hidden_def(memchr)`; uses word masks to detect matching bytes and labels for unaligned, aligned, byte, fail, and success exits.

## Control Flow
It checks initial unaligned bytes, then scans aligned words for candidate matching bytes. Candidate words branch to byte-resolution labels that return the exact address; exhaustion returns NULL.

## Dependencies
Depends on Meta assembler syntax and uClibc symbol macros; string routines include `<features.h>` where alias/feature behavior is needed.

## Integration Points
Provides the Meta architecture override for libc `memchr` in the string directory.

## Risks
Risks include offset-specific unaligned reconstruction, direction handling for `memmove`, exact byte order during candidate-word resolution, and hidden alias consistency.

## Test/Build Signals
Build with the Meta assembler and run libc `memchr` tests for all alignments, short/long ranges, NUL or match positions at each byte in a word, and aliases where defined.
