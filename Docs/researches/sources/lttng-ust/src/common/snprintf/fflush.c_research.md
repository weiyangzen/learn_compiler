# Research: sources/lttng-ust/src/common/snprintf/fflush.c

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/snprintf/fflush.c`
- Purpose: internal flush routine for the custom stdio/snprintf subsystem.
- Important symbols: `ust_safe_fflush`, `__sflush`.
- Dependencies/configuration: operates on `LTTNG_UST_LFILE` and write callbacks from `local.h`/`various.h`.
- Integration role: used by buffered output paths in `vfprintf.c`/`fvwrite.c`.
- Risks: all error signaling is via FILE flags and `EOF`; only write-capable streams are supported; global “flush all files” behavior is stubbed out.
- Study notes: this is a minimal vendored stdio subset, not a full libc implementation.
