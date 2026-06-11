# Research: sources/sysprof/src/sysprof/sysprof-series.h

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-series.h`
Purpose: Public API for the abstract series wrapper.
Important symbols/configuration: Manual type macros rather than `G_DECLARE_*`; exposes `get/set_model` and `get/set_title`; includes autoptr cleanup.
Dependencies/integration: External code can treat subclasses as `GListModel`s with shared title/model properties.
Risks/study notes: Public header hides subclass hooks; extension requires the private header.
