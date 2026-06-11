# Research: sources/lttng-tools/include/lttng/condition/evaluation.h

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/condition/evaluation.h`
Public opaque evaluation API with status enum, type query, and destroy. It is intentionally minimal because subtype-specific accessors live in specialized headers such as buffer-usage evaluation APIs. Study note: evaluation type mirrors condition type, not a separate enum family.
