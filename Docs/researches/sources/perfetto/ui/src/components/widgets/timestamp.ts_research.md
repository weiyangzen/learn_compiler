# Research: sources/perfetto/ui/src/components/widgets/timestamp.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/timestamp.ts`
- Purpose: popup timestamp widget with hover synchronization and multiple display formats.
- Important symbols: `Timestamp` component, `formatTimestamp()`, raw copy menu item, and injected `TimestampFormatMenuItem`.
- Dependencies/integration: depends on `trace.timeline` for hover cursor and format settings, `renderTimecode`, `Time.format*`, and `TimestampFormat` enum.
- Risks/study notes: `formatTimestamp` exhaustiveness is enforced with `never`; displayed time uses `timeline.toDomainTime(ts)` before formatting, while copied value is always raw trace timestamp.
