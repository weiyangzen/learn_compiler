# Research: sources/sysprof/src/sysprof/sysprof-time-filter-model.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-time-filter-model.c`
Purpose: `GListModel` wrapper that exposes only the slice of a time-sorted source model inside a requested `SysprofTimeSpan`.
Important symbols/configuration: Holds a `GtkExpression` for item time extraction, a `GtkSliceListModel` for the active slice, `inclusive` mode to extend one item left/right, and binary-search helpers `binary_search_gte/lte`; defaults to expression `SYSPROF_TYPE_DOCUMENT_FRAME.time` and an unbounded span.
Dependencies/integration: Assumes source model is ordered by the expression’s `int64` time value; used to cheaply window time-series and event models without copying.
Risks/study notes: Correctness depends on source sort order; binary-search edge handling is subtle and worth testing; `set_expression()` notifies but does not call `update()`, so changing expression after model setup leaves slice bounds stale until another triggering change occurs.
