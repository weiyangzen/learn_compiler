# Research: sources/uclibc-ng/libc/string/ia64/strchr.S

## Purpose
IA-64 optimized `strchr`, locating a character or NUL in a C string.

## Important APIs/Data Structures
Uses `mux1`, `czx1`, `byte replication in chrx8`, `position registers poschr/pos0`, `and hidden strchr plus index` alias.

## Control Flow
Initial unaligned bytes are checked one at a time. The aligned loop loads words, detects target and NUL bytes in parallel, resolves which position came first, and returns match or NULL.

## Dependencies
Depends on `<sysdep.h> for entry/hidden branch macros and`, `for pipelined routines`, `softpipe.h or local MEMLAT definitions. It relies on IA-64 instructions such as rotating registers`, `predicate registers`, `br.ctop`, `czx1`, `and mux1`.

## Integration Points
Provides the IA-64 architecture override for libc `strchr` in the uClibc string directory and exports visibility through uClibc hidden/alias macros where present (libc_hidden_def, strong_alias).

## Risks
Correctness risks are concentrated in alignment math, speculative loads near page boundaries, predicate state restoration, rotating-register loop counts, and exact C string/memory edge cases such as zero length or terminator in the first word.

## Test/Build Signals
Build signal is successful IA-64 assembly and link of `strchr`. Runtime tests should cover all source/destination alignments, short lengths around thresholds, page-boundary inputs, and alias behavior where present.
