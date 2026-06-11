# Research: sources/sysprof/src/sysprof/sysprof-time-span-layer.h

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-time-span-layer.h`
Purpose: Public API for the time-span chart layer.
Important symbols/configuration: Exposes creation plus axis/series/color setters and getters.
Dependencies/integration: Intended for use inside Sysprof chart compositions.
Risks/study notes: Read-only normalized-series properties exist only at the GObject level, not via explicit header API.
