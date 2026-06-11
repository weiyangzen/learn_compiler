# Research: sources/perfetto/ui/src/components/time_utils.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/time_utils.ts`
- Purpose: renders timecodes and formats durations according to trace timeline settings.
- Important symbols: `renderTimecode()`, `formatDuration()`, internal `renderFormattedDuration()`.
- Dependencies/integration: depends on `Trace.timeline.timestampFormat` and `durationPrecision`, plus `Duration`/`Time` helpers and public timeline enums.
- Risks/study notes: exhaustive `switch` statements throw on unexpected enum values; “UTC/TraceTz/Timecode/CustomTimezone” duration formatting all route through the same duration-precision branch.
