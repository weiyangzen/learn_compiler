# Research: sources/sysprof/src/sysprof/sysprof-xy-series-item-private.h

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-xy-series-item-private.h`
- Purpose: private constructor declaration for per-item XY wrappers.
- Important symbols/configuration: `_sysprof_xy_series_item_new(item, x_expression, y_expression)`.
- Dependencies/integration: couples model items to GTK expressions for later numeric extraction.
- Risks/study notes: constructor is internal because ownership semantics are non-obvious and not suitable for public callers.
