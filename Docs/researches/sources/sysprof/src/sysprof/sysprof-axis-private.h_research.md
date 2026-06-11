# Research: sources/sysprof/src/sysprof/sysprof-axis-private.h

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof/sysprof-axis-private.h`
- Purpose: private extension of the abstract `SysprofAxis` type with class vfuncs and inline dispatch helpers.
- Important symbols:
  - instance data currently only stores `title`.
  - vfuncs: `get_min_value`, `normalize`, optional `is_pathological`.
  - inline wrappers `_sysprof_axis_get_min_value()`, `_sysprof_axis_normalize()`, `_sysprof_axis_is_pathological()`, plus `_sysprof_axis_emit_range_changed()`.
- Dependencies: public `sysprof-axis.h`.
- Integration role: internal polymorphic contract for chart/value-axis implementations.
- Risks: uses old-style `G_TYPE_INSTANCE_GET_CLASS` macro; callers must ensure subclasses implement required vfuncs.
- Study notes: pathological-axis detection is optional and defaults false.
