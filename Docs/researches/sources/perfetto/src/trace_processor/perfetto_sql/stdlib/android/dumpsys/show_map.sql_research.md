# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/dumpsys/show_map.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/dumpsys/show_map.sql`
Purpose: parses textual `SHOW MAP` dumpstate sections into a structured smaps-like table. Important symbols: staging tables `_show_maps`, `_show_maps_process`, `_show_maps_process_boundary`, final `android_dumpsys_show_map`. Deps: `android_dumpstate`, string functions, window `lead`. Integration role: converts unstructured dump text into queryable per-mapping memory stats. Risks/study notes: whitespace-to-CSV normalization is heuristic (“replace two spaces five times”), depends on section/header formats, and intentionally drops `TOTAL` rows.
