# Research: sources/sysprof/src/sysprof/sysprof-time-scrubber.h

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-time-scrubber.h`
Purpose: Public API for the interactive time scrubber.
Important symbols/configuration: Constructor, session accessors, and `add_chart()`.
Dependencies/integration: Used as a container widget for multiple timeline charts.
Risks/study notes: Additional children are expected through buildable type `"chart"` or manual `add_chart()` calls.
