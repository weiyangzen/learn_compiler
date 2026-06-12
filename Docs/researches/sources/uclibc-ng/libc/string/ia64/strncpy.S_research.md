# Research: sources/uclibc-ng/libc/string/ia64/strncpy.S

## Purpose
IA-64 optimized bounded string copy with zero padding.

## Important APIs/Data Structures
Uses rotating registers, zero detection, `dest2` for paired zero stores, and hidden `strncpy`.

## Control Flow
For small sizes it copies byte-by-byte. Longer copies align source and copy words until NUL or count exhaustion; if NUL occurs before `n`, it pads the remaining destination with zeros using word and byte stores.

## Dependencies
Depends on `<sysdep.h> for entry/hidden branch macros and`, `for pipelined routines`, `softpipe.h or local MEMLAT definitions. It relies on IA-64 instructions such as rotating registers`, `predicate registers`, `br.ctop`, `czx1`, `and mux1`.

## Integration Points
Provides the IA-64 architecture override for libc `strncpy` in the uClibc string directory and exports visibility through uClibc hidden/alias macros where present (libc_hidden_def).

## Risks
Correctness risks are concentrated in alignment math, speculative loads near page boundaries, predicate state restoration, rotating-register loop counts, and exact C string/memory edge cases such as zero length or terminator in the first word.

## Test/Build Signals
Build signal is successful IA-64 assembly and link of `strncpy`. Runtime tests should cover all source/destination alignments, short lengths around thresholds, page-boundary inputs, and alias behavior where present.
