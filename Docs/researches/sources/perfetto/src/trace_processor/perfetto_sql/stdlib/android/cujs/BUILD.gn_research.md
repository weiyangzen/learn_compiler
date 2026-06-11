# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/cujs/BUILD.gn

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/cujs/BUILD.gn`
Purpose: manifest for CUJ-related SQL. Important config: sources `base.sql`, `cuj_frame_counters.sql`, `sysui_cujs.sql`, `threads.sql`. Integration role: groups jank/latency CUJ analysis pieces. Risks/study notes: CUJ logic is spread across multiple files with shared internal tables, so coupling is high.
