# Research: sources/lttng-ust/src/common/strutils.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/strutils.h`
- Purpose: declarations for the star-glob utility helpers.
- Important symbols: the three exported `strutils_*` functions.
- Dependencies/configuration: internal hidden-visibility utility header.
- Integration role: exposes the matching helpers without leaking implementation details.
- Risks: none beyond the intentionally limited glob feature set.
- Study notes: pair with `strutils.c`; no extra behavior is hidden here.
