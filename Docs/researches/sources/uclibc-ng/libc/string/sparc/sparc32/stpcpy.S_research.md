# Research: sources/uclibc-ng/libc/string/sparc/sparc32/stpcpy.S

## Purpose
SPARC v7 optimized `stpcpy`, copying a NUL-terminated string and returning the terminator location in the destination.

## Important APIs/Data Structures
Uses word zero-detection masks and `ENTRY(stpcpy)`; `%o0`/`%o1` are destination/source and return is adjusted to the copied terminator.

## Control Flow
Aligns the source, then copies words while testing for a zero byte, falling back to byte checks to place the terminator-return address precisely.

## Dependencies
Depends on `_glibc_inc.h` via the top-level SPARC wrapper for `ENTRY`/`END` macros, and on SPARC v7 assembler syntax and register conventions.

## Integration Points
Included by the corresponding top-level `sparc/stpcpy.S` wrapper when building 32-bit non-V9B SPARC targets.

## Risks
The algorithms deliberately read words after alignment and then confirm bytes; page-boundary safety, length accounting, and high-bit false positives in zero-detection are the main risks. Comments note optional `EIGHTBIT_NOT_RARE` behavior for string scans.

## Test/Build Signals
Assemble for SPARC32 and run libc tests for `stpcpy` with unaligned addresses, empty strings or zero lengths where applicable, high-bit bytes, and boundary/tail cases.
