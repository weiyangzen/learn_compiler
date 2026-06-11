# Research: sources/sysprof/src/sysprof/sysprof-session.h

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-session.h`
Purpose: Public API for session state management.
Important symbols/configuration: Exposes document/filter/time-span getters, time axes, selection/zoom operations, and mark filtering.
Dependencies/integration: Core state object referenced by sections, scrubbers, wrappers, and utilities.
Risks/study notes: Public header does not expose setters for most boolean tuning flags even though they exist as GObject properties.
