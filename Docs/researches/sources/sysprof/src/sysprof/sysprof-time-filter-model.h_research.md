# Research: sources/sysprof/src/sysprof/sysprof-time-filter-model.h

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-time-filter-model.h`
Purpose: Public API for constructing and configuring the time-windowing model.
Important symbols/configuration: Exposes model, expression, and time-span accessors.
Dependencies/integration: Consumers can supply alternate expressions for non-default timestamp fields.
Risks/study notes: Header does not expose the `inclusive` property even though implementation supports it through GObject properties.
