# Research: sources/sysprof/src/sysprof/sysprof-weighted-callgraph-view.h

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-weighted-callgraph-view.h`
- Purpose: public declaration for the weighted callgraph view widget.
- Important symbols/configuration: type macros and constructor declaration.
- Dependencies/integration: extends `SysprofCallgraphView`.
- Risks/study notes: header declares `sysprof_weighted_weighted_callgraph_view_new()` while implementation exports `sysprof_weighted_callgraph_view_new()`, a notable API mismatch that would break callers or linking.
