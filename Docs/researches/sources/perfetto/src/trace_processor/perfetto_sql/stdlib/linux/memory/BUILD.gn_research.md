# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/memory/BUILD.gn

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/memory/BUILD.gn`
Purpose: GN manifest for Linux memory utilities.

Important symbols/configuration: exports `general.sql`, `high_watermark.sql`, `process.sql`.

Dependencies: `perfetto_sql.gni`.

Integration role: groups process-memory timeline helpers.

Risks/study notes: ordering supports `process` and `high_watermark` includes.
