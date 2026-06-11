# Research: sources/sysprof/src/sysprof/sysprof-normalized-series.h

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-normalized-series.h`
Public API for normalized series. Exposes constructor, property accessors, and value-array access. Risks/study notes: declared `sysprof_normalized_series_value_at()` name does not match implementation (`get_value_at`), so this header/implementation pair appears inconsistent.
