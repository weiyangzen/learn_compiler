# Research: sources/lttng-ust/src/common/snprintf/fvwrite.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/snprintf/fvwrite.h`
- Purpose: declares the vectored-I/O structures and writer function for the custom formatter.
- Important symbols: `struct __lttng_ust_siov`, `struct __lttng_ust_suio`, `__sfvwrite`.
- Dependencies/configuration: shared by `vfprintf.c` and `fvwrite.c`.
- Integration role: small internal ABI for batched output emission.
- Risks: `uio_resid` is `int`, so callers must keep aggregate sizes within that range.
- Study notes: the design mirrors BSD stdio internals rather than POSIX `writev` directly.
