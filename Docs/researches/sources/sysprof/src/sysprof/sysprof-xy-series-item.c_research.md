# Research: sources/sysprof/src/sysprof/sysprof-xy-series-item.c

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-xy-series-item.c`
- Purpose: per-model-item wrapper object that evaluates X and Y `GtkExpression`s against an underlying item.
- Important symbols/configuration: `SysprofXYSeriesItem` stores `item`, `x_expression`, `y_expression`; readable `item` property; `sysprof_xy_series_item_get_x_value()` / `_get_y_value()` call `gtk_expression_evaluate()`.
- Dependencies/integration: used by `SysprofXYSeries` as its `series_item_type`, likely feeding normalized-series/chart code.
- Risks/study notes: `_sysprof_xy_series_item_new()` stores `item` without a visible `g_object_ref()`, but `finalize()` unrefs it, so correctness depends on callers transferring ownership; that is a significant ownership hazard if the base series code passes only a borrowed model item.
