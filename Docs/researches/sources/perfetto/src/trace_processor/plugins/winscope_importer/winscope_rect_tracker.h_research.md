# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_rect_tracker.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_rect_tracker.h`
Purpose: declares the rect dedup tracker. Important symbols are the borrowed `TraceProcessorContext*` and `rows_` flat hash map keyed by `geometry::Rect`. Integration role is shared cache state inside `WinscopeContext`. Risks/study: `GetOrInsertRow` takes a non-const `geometry::Rect&` even though this excerpt does not mutate it.
