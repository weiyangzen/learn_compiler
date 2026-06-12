# Research: sources/uclibc-ng/libc/string/ia64/memcmp.S

## Purpose
IA-64 optimized `memcmp` comparing two memory ranges and returning byte ordering difference.

## Important APIs/Data Structures
Defines thresholds `OP_T_THRES`, `OPSIZ`, `MEMLAT; uses rotating registers`, `aligned/unaligned load handling`, `and hidden memcmp plus optional bcmp` alias.

## Control Flow
Short ranges use a byte loop. Longer ranges align source, use word loads and software-pipelined comparison loops, then finish remaining bytes and compute signed ordering from the first differing byte.

## Dependencies
Depends on `<sysdep.h> for entry/hidden branch macros and`, `for pipelined routines`, `softpipe.h or local MEMLAT definitions. It relies on IA-64 instructions such as rotating registers`, `predicate registers`, `br.ctop`, `czx1`, `and mux1`.

## Integration Points
Provides the IA-64 architecture override for libc `memcmp` in the uClibc string directory and exports visibility through uClibc hidden/alias macros where present (libc_hidden_def, strong_alias).

## Risks
Correctness risks are concentrated in alignment math, speculative loads near page boundaries, predicate state restoration, rotating-register loop counts, and exact C string/memory edge cases such as zero length or terminator in the first word.

## Test/Build Signals
Build signal is successful IA-64 assembly and link of `memcmp`. Runtime tests should cover all source/destination alignments, short lengths around thresholds, page-boundary inputs, and alias behavior where present.
