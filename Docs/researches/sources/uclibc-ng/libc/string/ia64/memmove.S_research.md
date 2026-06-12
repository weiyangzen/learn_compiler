# Research: sources/uclibc-ng/libc/string/ia64/memmove.S

## Purpose
IA-64 optimized overlap-safe `memmove`.

## Important APIs/Data Structures
Uses `OP_T_THRES`, `OPSIZ`, `computed overlap checks`, `forward and backward copy paths`, `jump tables for shift-specific loops`, `and hidden memmove`.

## Control Flow
Zero length exits. Non-overlap or destination-before-source uses forward copy similar to memcpy; true overlap copies from the end backward, with aligned word loops where possible and byte fallback for small or unaligned cases.

## Dependencies
Depends on `<sysdep.h> for entry/hidden branch macros and`, `for pipelined routines`, `softpipe.h or local MEMLAT definitions. It relies on IA-64 instructions such as rotating registers`, `predicate registers`, `br.ctop`, `czx1`, `and mux1`.

## Integration Points
Provides the IA-64 architecture override for libc `memmove` in the uClibc string directory and exports visibility through uClibc hidden/alias macros where present (libc_hidden_def).

## Risks
Correctness risks are concentrated in alignment math, speculative loads near page boundaries, predicate state restoration, rotating-register loop counts, and exact C string/memory edge cases such as zero length or terminator in the first word.

## Test/Build Signals
Build signal is successful IA-64 assembly and link of `memmove`. Runtime tests should cover all source/destination alignments, short lengths around thresholds, page-boundary inputs, and alias behavior where present.
