# Research: sources/uclibc-ng/libc/string/sparc/sparc32/memchr.S

## Purpose
SPARC v7 optimized `memchr` scanning up to `n` bytes for a target byte.

## Important APIs/Data Structures
Uses `%o0 buffer`, `%o1 byte`, `%o2 length`, `replicated-byte masks 0x01010101/0x80808080`, `and ENTRY(memchr)`.

## Control Flow
Aligns the pointer with byte checks, then tests words using xor/subtract mask logic to find candidate matching bytes, with byte-level confirmation and length-tail handling.

## Dependencies
Depends on `_glibc_inc.h` via the top-level SPARC wrapper for `ENTRY`/`END` macros, and on SPARC v7 assembler syntax and register conventions.

## Integration Points
Included by the corresponding top-level `sparc/memchr.S` wrapper when building 32-bit non-V9B SPARC targets.

## Risks
The algorithms deliberately read words after alignment and then confirm bytes; page-boundary safety, length accounting, and high-bit false positives in zero-detection are the main risks. Comments note optional `EIGHTBIT_NOT_RARE` behavior for string scans.

## Test/Build Signals
Assemble for SPARC32 and run libc tests for `memchr` with unaligned addresses, empty strings or zero lengths where applicable, high-bit bytes, and boundary/tail cases.
