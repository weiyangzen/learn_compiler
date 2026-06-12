# Research: sources/uclibc-ng/libc/string/sparc/sparc32/strlen.S

## Purpose
SPARC v7 optimized `strlen`, returning the number of bytes before the first NUL.

## Important APIs/Data Structures
Uses `%o0 as scan pointer`, `%o1` original pointer, and word zero-detection masks.

## Control Flow
Checks initial unaligned bytes, then scans words for zero candidates and computes the byte offset from the original pointer once the terminator word is found.

## Dependencies
Depends on `_glibc_inc.h` via the top-level SPARC wrapper for `ENTRY`/`END` macros, and on SPARC v7 assembler syntax and register conventions.

## Integration Points
Included by the corresponding top-level `sparc/strlen.S` wrapper when building 32-bit non-V9B SPARC targets.

## Risks
The algorithms deliberately read words after alignment and then confirm bytes; page-boundary safety, length accounting, and high-bit false positives in zero-detection are the main risks. Comments note optional `EIGHTBIT_NOT_RARE` behavior for string scans.

## Test/Build Signals
Assemble for SPARC32 and run libc tests for `strlen` with unaligned addresses, empty strings or zero lengths where applicable, high-bit bytes, and boundary/tail cases.
