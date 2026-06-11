# Research: sources/lttng-ust/src/common/snprintf/various.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/snprintf/various.h`
- Purpose: defines the custom `LTTNG_UST_LFILE` structure, stdio flag bits, and formatter-visible helper declarations.
- Important symbols: `LTTNG_UST_LFILE`, `__S*` flag constants, `__sferror`, and declarations for `ust_safe_fflush`, `ust_safe_vfprintf`, `ust_safe_mbrtowc`.
- Dependencies/configuration: foundational header for the entire vendored snprintf subsystem.
- Integration role: replaces libc `FILE` internals with a self-contained ABI that the formatter controls.
- Risks: structure layout is tightly coupled to all helper code; not suitable as a public API.
- Study notes: this is the core data model to understand before reading `vfprintf.c`.
