# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/frames/BUILD.gn

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/frames/BUILD.gn`
Purpose: manifest for frame-related Android SQL. Important config: `jank_type.sql`, `per_frame_metrics.sql`, `timeline.sql`, `timeline_maxsdk28.sql`. Integration role: packages frame timeline reconstruction and metrics. Risks/study notes: split between SDK-era logic files implies compatibility complexity.
