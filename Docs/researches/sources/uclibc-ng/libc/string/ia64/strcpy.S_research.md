# Research: sources/uclibc-ng/libc/string/ia64/strcpy.S

## Purpose
IA-64 optimized `strcpy`, copying through the NUL terminator.

## Important APIs/Data Structures
Uses byte warm-up, `MEMLAT 2`, `rotating registers`, `mux1/czx1 zero detection`, `and hidden strcpy`.

## Control Flow
Short or unaligned prefix copies byte-by-byte. The bulk path aligns source, loads words, detects the zero byte, stores complete nonzero words, then writes the final partial bytes including NUL.

## Dependencies
Depends on `<sysdep.h> for entry/hidden branch macros and`, `for pipelined routines`, `softpipe.h or local MEMLAT definitions. It relies on IA-64 instructions such as rotating registers`, `predicate registers`, `br.ctop`, `czx1`, `and mux1`.

## Integration Points
Provides the IA-64 architecture override for libc `strcpy` in the uClibc string directory and exports visibility through uClibc hidden/alias macros where present (libc_hidden_def).

## Risks
Correctness risks are concentrated in alignment math, speculative loads near page boundaries, predicate state restoration, rotating-register loop counts, and exact C string/memory edge cases such as zero length or terminator in the first word.

## Test/Build Signals
Build signal is successful IA-64 assembly and link of `strcpy`. Runtime tests should cover all source/destination alignments, short lengths around thresholds, page-boundary inputs, and alias behavior where present.
