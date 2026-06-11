# Research: sources/perfetto/ui/src/base/time.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/time.ts`
Purpose: foundational time/duration model around bigint nanosecond-like units, plus formatting, spans, and timezone/date helpers. Important symbols: branded `time`, `duration`, `Time`, `Duration`, `Timecode`, `TimeSpan`, `formatDate`, `formatTimezone`, and `timezoneOffsetMap`. Dependencies/integration: relies on `BigintMath`, `Brand`, `assertTrue`; widely usable across trace/time UI code. Risks/study notes: many conversions go through `Number` and are explicitly lossy/slow; `TimeSpan.contains()` is half-open; `currentDateHourAndMinute()` mixes ISO date with local hour/minute extraction.
