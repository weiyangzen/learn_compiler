# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/counters/BUILD.gn

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/counters/BUILD.gn`
Purpose: GN source-set registration for the `counters` stdlib module.

Important symbols/configuration: `perfetto_sql_source_set("counters")` exports `global_tracks.sql` and `intervals.sql`.

Dependencies: imports `perfetto_sql.gni`.

Integration role: build manifest for SQL module packaging.

Risks/study notes: no declared deps, so these files are expected to be self-contained or only use intrinsic/global functionality.
