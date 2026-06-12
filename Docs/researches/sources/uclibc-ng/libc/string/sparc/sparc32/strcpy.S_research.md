# Research: sources/uclibc-ng/libc/string/sparc/sparc32/strcpy.S

## Purpose
SPARC v7 optimized `strcpy`, copying a NUL-terminated string and returning the original destination.

## Important APIs/Data Structures
Uses `%o0 destination`, `%o1 source`, `saved original destination in %g2`, and zero-detection masks.

## Control Flow
Aligns the source and sometimes destination, copies word-sized data while no zero candidate is found, then finishes byte-by-byte at the terminator.

## Dependencies
Depends on `_glibc_inc.h` via the top-level SPARC wrapper for `ENTRY`/`END` macros, and on SPARC v7 assembler syntax and register conventions.

## Integration Points
Included by the corresponding top-level `sparc/strcpy.S` wrapper when building 32-bit non-V9B SPARC targets.

## Risks
The algorithms deliberately read words after alignment and then confirm bytes; page-boundary safety, length accounting, and high-bit false positives in zero-detection are the main risks. Comments note optional `EIGHTBIT_NOT_RARE` behavior for string scans.

## Test/Build Signals
Assemble for SPARC32 and run libc tests for `strcpy` with unaligned addresses, empty strings or zero lengths where applicable, high-bit bytes, and boundary/tail cases.
