# Research: sources/lttng-ust/include/lttng/ust-tracepoint-event-nowrite.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-tracepoint-event-nowrite.h`
Purpose: macro mapping layer for `*_nowrite` field declarations in tracepoint provider definitions. Each public macro forwards to an internal generator macro with `nowrite = 1`, including integer, float, array, sequence, string, enum, and blob variants. Integration role is one phase input to `ust-tracepoint-event.h`; risk is total dependence on prior macro setup and correct staged inclusion.
