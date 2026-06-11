# Research: sources/lttng-ust/src/common/snprintf/fvwrite.c

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/snprintf/fvwrite.c`
- Purpose: bulk write engine for the custom stdio layer, handling unbuffered, fully buffered, line-buffered, and string-backed streams.
- Important symbols: `__sfvwrite`.
- Dependencies/configuration: relies on `LTTNG_UST_LFILE` flags, `ust_safe_fflush`, and `struct __lttng_ust_suio`.
- Integration role: lower-level output path used by `ust_safe_vfprintf`.
- Risks: behavior differs significantly by flag combinations; string streams can realloc dynamically in `__SALC|__SSTR` mode; errors are latched via `__SERR`.
- Study notes: the fully buffered `__SSTR` special case explains how `snprintf` can report required length even if the backing buffer is too small.
