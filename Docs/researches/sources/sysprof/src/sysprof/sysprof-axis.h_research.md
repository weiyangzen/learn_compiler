# Research: sources/sysprof/src/sysprof/sysprof-axis.h

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof/sysprof-axis.h`
- Purpose: public header for the abstract `SysprofAxis`.
- Important API: type macros, title getter/setter, autoptr cleanup.
- Dependencies: GLib object system and `sysprof-capture.h`.
- Integration role: lightweight shared interface for UI/chart code.
- Risks: public surface is intentionally small; subclass-specific behavior is private-only.
- Study notes: there is no public normalize API; normalization is internal to the chart subsystem.
