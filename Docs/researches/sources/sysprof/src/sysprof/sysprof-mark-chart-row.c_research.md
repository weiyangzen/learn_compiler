# Research: sources/sysprof/src/sysprof/sysprof-mark-chart-row.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-mark-chart-row.c`
Purpose: row widget containing a `SysprofChart`/`SysprofTimeSpanLayer` plus context-menu actions for mark visibility/filtering. Important symbols: actions `markchartrow.toggle-catalog` and `markchartrow.filter-by-mark`; `sysprof_mark_chart_row_activate_layer_item_cb()` selects/zooms session time to a clicked mark span; `button_pressed_cb()` lazily builds a `GtkPopoverMenu` from a template `GMenuModel`. Dependencies: `SysprofMarkChartItem`, `SysprofSession`, `SysprofMarksSectionModelItem`, chart/time-span layer, GTK gestures/popovers. Integration role: interactive per-catalog visualization row in the marks section. Risks/study notes: context menu is parented lazily and survives until dispose; activation ignores zero-duration marks.
