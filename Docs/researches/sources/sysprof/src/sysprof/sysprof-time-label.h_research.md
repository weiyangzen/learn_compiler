# Research: sources/sysprof/src/sysprof/sysprof-time-label.h

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-time-label.h`
Purpose: Public declaration of the time label widget and its formatting controls.
Important symbols/configuration: Constructor plus getters/setters for zero visibility, duration, and time offset.
Dependencies/integration: Reusable presentation widget for timelines and inspectors.
Risks/study notes: API exposes both duration and offset even though the underlying widget is mode-based.
