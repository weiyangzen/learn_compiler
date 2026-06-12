# Research: sources/uclibc-ng/libc/string/sparc/sparc32/memset.S

## Purpose
SPARC v7 optimized `memset`, with optional legacy `bzero` entry.

## Important APIs/Data Structures
Defines `ZERO_BIG_BLOCK and ZERO_LAST_BLOCKS; uses %o0 destination`, `%o1 value/remaining count`, `%o2` length, and replicated fill words.

## Control Flow
Replicates the byte fill, aligns the destination, stores large 64-byte blocks, then handles word and byte tails.

## Dependencies
Depends on `_glibc_inc.h` via the top-level SPARC wrapper for `ENTRY`/`END` macros, and on SPARC v7 assembler syntax and register conventions.

## Integration Points
Included by the corresponding top-level `sparc/memset.S` wrapper when building 32-bit non-V9B SPARC targets.

## Risks
The algorithms deliberately read words after alignment and then confirm bytes; page-boundary safety, length accounting, and high-bit false positives in zero-detection are the main risks. Comments note optional `EIGHTBIT_NOT_RARE` behavior for string scans.

## Test/Build Signals
Assemble for SPARC32 and run libc tests for `memset` with unaligned addresses, empty strings or zero lengths where applicable, high-bit bytes, and boundary/tail cases.
