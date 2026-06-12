# Research: sources/uclibc-ng/libc/string/ia64/memcpy.S

## Purpose
IA-64 optimized `memcpy` for non-overlapping memory copies.

## Important APIs/Data Structures
Defines fetch/store tuning macros, `LOOP(shift)` generators, rotating register counts, optional floating-point load/store paths, and `ENTRY(memcpy)`.

## Control Flow
Returns immediately on zero length, aligns destination, chooses aligned or shifted unaligned word-copy loops, optionally prefetches, copies bulk data with software pipelining, and handles byte tails.

## Dependencies
Depends on `<sysdep.h> for entry/hidden branch macros and`, `for pipelined routines`, `softpipe.h or local MEMLAT definitions. It relies on IA-64 instructions such as rotating registers`, `predicate registers`, `br.ctop`, `czx1`, `and mux1`.

## Integration Points
Provides the IA-64 architecture override for libc `memcpy` in the uClibc string directory and exports visibility through uClibc hidden/alias macros where present (libc_hidden_def).

## Risks
Correctness risks are concentrated in alignment math, speculative loads near page boundaries, predicate state restoration, rotating-register loop counts, and exact C string/memory edge cases such as zero length or terminator in the first word.

## Test/Build Signals
Build signal is successful IA-64 assembly and link of `memcpy`. Runtime tests should cover all source/destination alignments, short lengths around thresholds, page-boundary inputs, and alias behavior where present.
