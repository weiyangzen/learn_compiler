# Research: sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_record.h

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_record.h`
- Purpose: declares `FuchsiaRecord` and `FuchsiaThreadInfo`, the handoff object used after tokenization/reordering.
- Important symbols: `record_view_` owns the binary record bytes; nested `StringTableEntry` and `ThreadTableEntry` preserve only referenced table rows; `set_ticks_per_second` allows per-provider timestamp scaling.
- Dependencies/integration: positioned explicitly as the state needed “after arbitrary reordering,” matching `TraceSorter` usage in the parser.
- Risks/study notes: API exposes mutable `TraceBlobView*`; callers can mutate record view state if careless.
