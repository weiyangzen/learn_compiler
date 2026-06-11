# Research: sources/perfetto/src/trace_processor/metrics/sql/chrome/BUILD.gn

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/chrome/BUILD.gn`
- Purpose/config: defines the `perfetto_sql_source_set("chrome_sql")` bundle of Chrome metric SQL files.
- Important symbols: imports `perfetto.gni` and `perfetto_sql.gni`; guarded by `assert(enable_perfetto_trace_processor_sqlite)`.
- Dependencies/integration: build-system manifest controlling which SQL assets are compiled/packaged into the trace processor.
- Risks/study notes: target is intentionally not named `chrome` to avoid an iOS Chrome build conflict; source list is the authoritative visible inventory for this subset.
