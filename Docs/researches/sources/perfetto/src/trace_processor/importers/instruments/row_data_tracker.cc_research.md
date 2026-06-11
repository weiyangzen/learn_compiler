# Research: sources/perfetto/src/trace_processor/importers/instruments/row_data_tracker.cc

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/instruments/row_data_tracker.cc`
- Purpose: stores deduplicated rows’ referenced objects and hands back stable numeric ids plus pointers.
- Important symbols: `NewThread/GetThread`, `NewProcess/GetProcess`, `NewFrame/GetFrame`, `NewBacktrace/GetBacktrace`, `NewBinary/GetBinary`.
- Dependencies: `RowDataTracker` types and `PERFETTO_DCHECK`.
- Integration role: backing store for XML tokenizer’s `id/ref` entity reuse and row parser lookups.
- Risks: returned pointers point into `std::vector` storage, so callers must not hold them across further `emplace_back` on the same vector; current code appears to use them transiently.
