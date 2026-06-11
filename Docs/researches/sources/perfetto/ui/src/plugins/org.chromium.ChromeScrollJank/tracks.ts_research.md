# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/tracks.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/tracks.ts`
- Purpose: central track metadata/spec definitions for Chrome scroll-jank plugin tables and cross-track correlation subqueries.
- Important symbols: `TrackSpec`, constants `EVENT_LATENCY_TRACK`, `SCROLL_TIMELINE_TRACK`, `SCROLL_TIMELINE_V4_TRACK`, each with `tableName`, `uri`, `name`, `eventIdSqlSubqueryForEventLatency`.
- Dependencies/integration: imported by models, tracks, and details panels to avoid hard-coded duplication.
- Risks/study notes: doc comments are valuable here because they define intended cardinality between tracks. There is a typo in comments (`undeflying`) but no behavioral impact.
