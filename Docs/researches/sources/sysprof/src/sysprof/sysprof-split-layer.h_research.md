# Research: sources/sysprof/src/sysprof/sysprof-split-layer.h

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-split-layer.h`
Purpose: Public declaration of the split chart layer.
Important symbols/configuration: Getter/setter signatures are exposed, but parameter names in declarations appear swapped (`set_bottom(..., top)`, `set_top(..., bottom)`), though types are correct.
Dependencies/integration: Used as another `SysprofChartLayer`.
Risks/study notes: The swapped parameter names are harmless to ABI but confusing for readers and documentation tooling.
