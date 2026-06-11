# Research: sources/perfetto/ui/src/public/trace_info.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/trace_info.ts`
- Purpose: immutable metadata contract describing the loaded trace/session.
- Important symbols: `traceTitle`, `traceUrl`, `start/end`, `unixOffset`, `tzOffMin`, `traceTypes`, `hasFtrace`, `uuid`, `cached`, `downloadable`.
- Integration role: summary data for display, feature gating, and trace-file behaviors.
- Risk/study note: comments distinguish import errors from UI-side loading errors; callers may need both.
