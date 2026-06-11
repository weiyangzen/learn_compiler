# Research: sources/sysprof/src/sysprof/sysprof-xy-series-item.h

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-xy-series-item.h`
- Purpose: public accessors for XY series items.
- Important symbols/configuration: final GObject type, getters for item/X/Y values.
- Dependencies/integration: uses generic `GValue` output, allowing axis code to accept multiple numeric source types.
- Risks/study notes: header exposes evaluation helpers but not the constructor, reinforcing that items are created by the series framework.
