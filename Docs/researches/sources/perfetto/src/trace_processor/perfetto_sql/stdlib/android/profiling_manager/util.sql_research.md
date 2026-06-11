# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/profiling_manager/util.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/profiling_manager/util.sql`
Purpose: generates synthetic slices between start and nearest end-pattern matches. Key symbol: `_android_generate_start_to_end_slices`. Integration role: reusable helper used by profiling-manager startup analysis and potentially other slice-pairing use cases. Risks/study: only the closest future end slice is used per start slice; multiple candidate ends or overlapping sessions are not disambiguated beyond earliest timestamp.
