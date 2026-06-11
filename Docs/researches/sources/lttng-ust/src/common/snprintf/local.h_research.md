# Research: sources/lttng-ust/src/common/snprintf/local.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/snprintf/local.h`
- Purpose: private stdio-internal declarations and helper macros for the vendored formatter stack.
- Important symbols: prototypes like `__swsetup`, `__sflush`, `_SET_ORIENTATION` consumers, `cantwrite`, `HASUB`/`FREEUB`, `HASLB`/`FREELB`.
- Dependencies/configuration: aggregates `various.h`, `wcio.h`, and `fileext.h`.
- Integration role: common internal header across the `snprintf/` implementation.
- Risks: some declarations point to functionality that is stubbed or absent in the visible subset; callers must avoid paths requiring full stdio initialization.
- Study notes: the file makes clear this is adapted from BSD stdio internals, not a standalone formatter designed from scratch.
