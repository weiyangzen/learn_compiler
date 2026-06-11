# Research: sources/sysprof/src/sysprof/sysprof-normalized-series.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-normalized-series.c`
Purpose: derived `SysprofSeries` that lazily normalizes values from another series against a `SysprofAxis` using a `GtkExpression`. Important symbols: `values` array stores normalized doubles; `missing` `EggBitset` tracks positions needing recomputation; scheduler callback incrementally evaluates items and emits `items-changed` batches; axis `"range-changed"` invalidates all cached values; `inverted` flips normalized values as `1 - x`. Dependencies: `SysprofSeries`, `SysprofAxis`, GTK expressions, internal scheduler, `EggBitset`. Integration role: reusable transformation layer between raw numeric data and chart-ready normalized series items. Risks/study notes: `new()` ignores its `expression` argument and does not set the property, so normalization cannot work unless caller sets expression later; implementation defines `get_value_at()` but header declares `sysprof_normalized_series_value_at()`, indicating an API mismatch.
