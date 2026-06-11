# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/time_axis_panel.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/time_axis_panel.ts`
- Purpose: top timeline header axis showing trace start/duration and major tick labels in the active timestamp format.
- Important symbols/config: `height = 22`, `formatStart()` branches on `TimestampFormat`, `renderOffsetTimestamp`, `renderPanel`, `renderRawTimestamp`, and `renderTimecode`.
- Dependencies/integration: uses `trace.traceInfo`, `trace.timeline`, `TimeScale`, `formatDuration`, theme constants, and gridline helpers.
- Risks/study notes: mixed font sizing in `renderTimecode` appears intentional for two-line labels. Default branch throws on unknown timestamp formats; unlike some other files it uses a manual `never` error instead of `assertUnreachable`.
