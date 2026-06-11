# Research: sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_record.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_record.cc`
- Purpose: simple storage for a reordered Fuchsia record plus the subset of string/thread-table entries needed to interpret it later.
- Important symbols: `InsertString`/`GetString` and `InsertThread`/`GetThread` use linear vectors of table entries; `ticks_per_second_` defaults to `1e9`.
- Dependencies/integration: works with `StringPool::Id`, `TraceBlobView`, and `FuchsiaTraceParser`/tokenizer.
- Risks/study notes: lookups are O(n) over local vectors, which is acceptable only if each record carries few referenced table entries. Missing lookups return default-constructed ids/info rather than explicit errors.
