# Research: sources/sysprof/src/sysprof/sysprof-xy-layer.h

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-xy-layer.h`
- Purpose: public API for XY chart layers.
- Important symbols/configuration: constructor declaration, flip-Y getter/setter, series getter/setter, X/Y axis getter/setter.
- Dependencies/integration: extends `SysprofChartLayer` and uses `SysprofXYSeries` plus generic `SysprofAxis`.
- Risks/study notes: public surface is simple, but constructor presence should be verified against implementation because it is not visible in the source chunk.
