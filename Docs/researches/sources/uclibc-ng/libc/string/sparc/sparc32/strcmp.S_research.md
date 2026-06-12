# Research: sources/uclibc-ng/libc/string/sparc/sparc32/strcmp.S

## Purpose
SPARC v7 optimized `strcmp`, comparing two NUL-terminated strings.

## Important APIs/Data Structures
Uses `%o0`/`%o1` string pointers, word zero-detection masks, and `ENTRY(strcmp)`.

## Control Flow
Starts with byte alignment checks, then compares aligned words when possible, detecting either a zero byte or a word difference before resolving the exact byte difference.

## Dependencies
Depends on `_glibc_inc.h` via the top-level SPARC wrapper for `ENTRY`/`END` macros, and on SPARC v7 assembler syntax and register conventions.

## Integration Points
Included by the corresponding top-level `sparc/strcmp.S` wrapper when building 32-bit non-V9B SPARC targets.

## Risks
The algorithms deliberately read words after alignment and then confirm bytes; page-boundary safety, length accounting, and high-bit false positives in zero-detection are the main risks. Comments note optional `EIGHTBIT_NOT_RARE` behavior for string scans.

## Test/Build Signals
Assemble for SPARC32 and run libc tests for `strcmp` with unaligned addresses, empty strings or zero lengths where applicable, high-bit bytes, and boundary/tail cases.
