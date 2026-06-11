# Research: sources/sysprof/src/sysprof/sysprof-value-axis.h

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-value-axis.h`
- Purpose: public type/API for numeric axes.
- Important symbols/configuration: manual type macros, constructor `sysprof_value_axis_new()`, min/max getters and setters, autoptr cleanup.
- Dependencies/integration: sits on top of `sysprof-axis.h`; likely used by chart layers and normalized-series code.
- Risks/study notes: public API is small and direct; no explicit constructor defaults beyond caller-supplied min/max.
