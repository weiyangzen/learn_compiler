# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/perf/BUILD.gn

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/perf/BUILD.gn`
Purpose: GN manifest for Linux perf analysis helpers.

Important symbols/configuration: exports `counters.sql`, `samples.sql`, `spe.sql`; conditionally adds `etm.sql` when `enable_perfetto_etm_importer`.

Dependencies: `perfetto_sql.gni`, GN flag.

Integration role: build-time gate for perf/ETM support.

Risks/study notes: ETM SQL availability depends on build config, not trace content alone.
