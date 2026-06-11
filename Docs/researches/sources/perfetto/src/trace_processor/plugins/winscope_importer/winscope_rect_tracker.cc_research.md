# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_rect_tracker.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_rect_tracker.cc`
Purpose: deduplicates rect rows in `__intrinsic_winscope_rect`. The single method `GetOrInsertRow` hashes a `geometry::Rect`, reuses an existing row id if present, or inserts a new storage row. Dependencies are `WinscopeRectTracker` state, `TraceStorage`, and `geometry::Rect` hashing/equality. Risks/study: dedup uses exact-double equality from `Rect::operator==`, not approximate geometry equality.
