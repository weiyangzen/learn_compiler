# Research: sources/lttng-ust/src/common/snprintf/floatio.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/snprintf/floatio.h`
- Purpose: declarations/constants for optional floating-point dtoa helpers in the vendored printf implementation.
- Important symbols: `MAXEXP`, `MAXFRACT`, `MAXEXPDIG`, `__hdtoa`, `__hldtoa`, `__ldtoa`.
- Dependencies/configuration: gated by `FLOATING_POINT` in `vfprintf.c`, which is currently commented out there.
- Integration role: documents the expected helper interface if floating-point formatting is enabled.
- Risks: if floating-point support is re-enabled, these helpers become hard dependencies; buffer-size assumptions are enforced with a preprocessor error.
- Study notes: visible code suggests current builds likely exclude float formatting.
