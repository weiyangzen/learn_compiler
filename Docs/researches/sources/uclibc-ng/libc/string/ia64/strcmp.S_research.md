# Research: sources/uclibc-ng/libc/string/ia64/strcmp.S

## Purpose
Compact IA-64 byte-loop `strcmp` implementation.

## Important APIs/Data Structures
Uses `ENTRY(strcmp)`, input registers `in0`/`in1`, byte temporaries `val1`/`val2`, and aliases `strcoll` to `strcmp` when locale is absent.

## Control Flow
Loads one byte from each string, continues while both bytes are nonzero and equal, then returns the arithmetic byte difference.

## Dependencies
Depends on `<sysdep.h> for entry/hidden branch macros and`, `for pipelined routines`, `softpipe.h or local MEMLAT definitions. It relies on IA-64 instructions such as rotating registers`, `predicate registers`, `br.ctop`, `czx1`, `and mux1`.

## Integration Points
Provides the IA-64 architecture override for libc `strcmp` in the uClibc string directory and exports visibility through uClibc hidden/alias macros where present (libc_hidden_def, strong_alias).

## Risks
Correctness risks are concentrated in alignment math, speculative loads near page boundaries, predicate state restoration, rotating-register loop counts, and exact C string/memory edge cases such as zero length or terminator in the first word.

## Test/Build Signals
Build signal is successful IA-64 assembly and link of `strcmp`. Runtime tests should cover all source/destination alignments, short lengths around thresholds, page-boundary inputs, and alias behavior where present.
