# Research: sources/sysprof/src/sysprof/sysprof-xy-series.c

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-xy-series.c`
- Purpose: `SysprofSeries` subclass that converts a `GListModel` into XY-valued series items using two GTK expressions.
- Important symbols/configuration: stores `x_expression` and `y_expression`; overrides `SysprofSeriesClass.get_series_item`; properties `x-expression` and `y-expression`; constructor `sysprof_xy_series_new(title, model, x_expression, y_expression)`.
- Dependencies/integration: relies on `sysprof-series-private.h` and private XY-series-item construction; expressions are GTK property/value expressions over list-model items.
- Risks/study notes: `sysprof_xy_series_set_y_expression()` notifies `PROP_X_EXPRESSION` instead of `PROP_Y_EXPRESSION`, so observers of Y-expression changes will miss updates; constructor consumes/ref-balances incoming model and expression objects after `g_object_new()`.
