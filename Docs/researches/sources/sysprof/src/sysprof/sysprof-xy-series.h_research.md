# Research: sources/sysprof/src/sysprof/sysprof-xy-series.h

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-xy-series.h`
- Purpose: public API for XY data series.
- Important symbols/configuration: constructor taking model plus X/Y expressions, expression getters/setters, manual type macros, autoptr cleanup.
- Dependencies/integration: builds on `SysprofSeries`; designed for chart consumers that want declarative extraction from model items.
- Risks/study notes: expression ownership is important for callers because constructor signature marks them transfer-full in the implementation docs.
