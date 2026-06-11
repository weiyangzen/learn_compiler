# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/profiling_manager/startup.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/profiling_manager/startup.sql`
Purpose: derives cold-start spans for redacted traces from limited slice visibility. Key symbols: `android_profiling_manager_cold_startup`; dependency is `android.profiling_manager.util`. Integration role: provides TTFF- and TTI-style startup slices when only the profiled process’s own slices are present. Risks/study: it assumes redacted traces contain just one profiled process and uses simple start/end slice pattern pairing.
