# Research: sources/sysprof/src/sysprof/sysprof-value-axis.c

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-value-axis.c`
- Purpose: numeric `SysprofAxis` implementation for chart/value normalization.
- Important symbols/configuration: `SysprofValueAxis` stores `min_value`, `max_value`, cached `distance`; overrides `SysprofAxisClass` hooks `get_min_value`, `normalize`, and `is_pathological`; properties `min-value` and `max-value`.
- Dependencies/integration: depends on `sysprof-axis-private.h` for virtual hooks and `_sysprof_axis_emit_range_changed()`; intended for chart layers needing numeric normalization.
- Risks/study notes: `get_as_double()` unsets the temporary `GValue` before reading it in the transformable-path branch, which is a logic bug; normalization divides by `distance`, so correctness relies on pathological axes being filtered elsewhere.
