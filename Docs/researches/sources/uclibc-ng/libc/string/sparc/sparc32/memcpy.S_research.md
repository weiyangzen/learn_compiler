# Research: sources/uclibc-ng/libc/string/sparc/sparc32/memcpy.S

## Purpose
SPARC v7 optimized `memcpy` and related copy entry points using macro-expanded chunk moves.

## Important APIs/Data Structures
Defines `MOVE_BIGCHUNK`, `MOVE_BIGALIGNCHUNK`, `reverse move macros`, `and other block/tail copy helpers; exports memcpy through ENTRY`.

## Control Flow
Handles small copies, alignment, forward word/doubleword chunks, reverse-style helper chunks where needed, and byte tails with extensive branch tables.

## Dependencies
Depends on `_glibc_inc.h` via the top-level SPARC wrapper for `ENTRY`/`END` macros, and on SPARC v7 assembler syntax and register conventions.

## Integration Points
Included by the corresponding top-level `sparc/memcpy.S` wrapper when building 32-bit non-V9B SPARC targets.

## Risks
The algorithms deliberately read words after alignment and then confirm bytes; page-boundary safety, length accounting, and high-bit false positives in zero-detection are the main risks. Comments note optional `EIGHTBIT_NOT_RARE` behavior for string scans.

## Test/Build Signals
Assemble for SPARC32 and run libc tests for `memcpy` with unaligned addresses, empty strings or zero lengths where applicable, high-bit bytes, and boundary/tail cases.
