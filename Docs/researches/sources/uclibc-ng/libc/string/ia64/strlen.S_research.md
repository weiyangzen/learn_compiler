# Research: sources/uclibc-ng/libc/string/ia64/strlen.S

## Purpose
IA-64 optimized `strlen`, computing length with word zero detection.

## Important APIs/Data Structures
Uses original address tracking, alignment prefix loop, `czx1` zero-byte position detection, and hidden `strlen`.

## Control Flow
Checks initial bytes until aligned, then scans 8-byte words for a zero byte. Once found, it subtracts the original address and adjusts by the byte position.

## Dependencies
Depends on `<sysdep.h> for entry/hidden branch macros and`, `for pipelined routines`, `softpipe.h or local MEMLAT definitions. It relies on IA-64 instructions such as rotating registers`, `predicate registers`, `br.ctop`, `czx1`, `and mux1`.

## Integration Points
Provides the IA-64 architecture override for libc `strlen` in the uClibc string directory and exports visibility through uClibc hidden/alias macros where present (libc_hidden_def).

## Risks
Correctness risks are concentrated in alignment math, speculative loads near page boundaries, predicate state restoration, rotating-register loop counts, and exact C string/memory edge cases such as zero length or terminator in the first word.

## Test/Build Signals
Build signal is successful IA-64 assembly and link of `strlen`. Runtime tests should cover all source/destination alignments, short lengths around thresholds, page-boundary inputs, and alias behavior where present.
