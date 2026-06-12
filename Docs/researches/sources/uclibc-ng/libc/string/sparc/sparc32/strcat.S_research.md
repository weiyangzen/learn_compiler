# Research: sources/uclibc-ng/libc/string/sparc/sparc32/strcat.S

## Purpose
SPARC v7 optimized `strcat`, finding the end of destination and appending source.

## Important APIs/Data Structures
Uses zero-byte detection masks, preserves original destination in a register, and exports `strcat` through `ENTRY`.

## Control Flow
First scans destination for its terminator using byte/word logic, then copies source to that point using the same zero-detect strategy as strcpy-like routines.

## Dependencies
Depends on `_glibc_inc.h` via the top-level SPARC wrapper for `ENTRY`/`END` macros, and on SPARC v7 assembler syntax and register conventions.

## Integration Points
Included by the corresponding top-level `sparc/strcat.S` wrapper when building 32-bit non-V9B SPARC targets.

## Risks
The algorithms deliberately read words after alignment and then confirm bytes; page-boundary safety, length accounting, and high-bit false positives in zero-detection are the main risks. Comments note optional `EIGHTBIT_NOT_RARE` behavior for string scans.

## Test/Build Signals
Assemble for SPARC32 and run libc tests for `strcat` with unaligned addresses, empty strings or zero lengths where applicable, high-bit bytes, and boundary/tail cases.
