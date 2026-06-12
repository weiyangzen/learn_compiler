# Research: sources/uclibc-ng/libc/string/sparc/sparc32/strchr.S

## Purpose
SPARC v7 optimized `strchr`, finding a byte or the terminating zero in a C string.

## Important APIs/Data Structures
Uses `%o0 string`, `%o1 target byte`, `replicated target and zero-detection masks`, `and ENTRY(strchr)`.

## Control Flow
Handles search-for-zero specially, aligns the pointer, scans words for target or NUL candidates, then confirms candidate bytes and returns match or NULL.

## Dependencies
Depends on `_glibc_inc.h` via the top-level SPARC wrapper for `ENTRY`/`END` macros, and on SPARC v7 assembler syntax and register conventions.

## Integration Points
Included by the corresponding top-level `sparc/strchr.S` wrapper when building 32-bit non-V9B SPARC targets.

## Risks
The algorithms deliberately read words after alignment and then confirm bytes; page-boundary safety, length accounting, and high-bit false positives in zero-detection are the main risks. Comments note optional `EIGHTBIT_NOT_RARE` behavior for string scans.

## Test/Build Signals
Assemble for SPARC32 and run libc tests for `strchr` with unaligned addresses, empty strings or zero lengths where applicable, high-bit bytes, and boundary/tail cases.
