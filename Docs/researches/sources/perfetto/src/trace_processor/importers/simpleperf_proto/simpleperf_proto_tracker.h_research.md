# Research: sources/perfetto/src/trace_processor/importers/simpleperf_proto/simpleperf_proto_tracker.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/simpleperf_proto/simpleperf_proto_tracker.h`
Purpose: shared metadata cache for simpleperf import. It stores file-to-symbol-table mappings, file-to-dummy-mapping pointers, and event types.

Important symbols: `AddSymbolTable`, `AddFileMapping`, `AddEventType`, plus lookup helpers returning `std::optional<StringId>` or raw `DummyMemoryMapping*`. Risks/study notes: the tracker is intentionally minimal and stores raw mapping pointers, so its lifetime must remain strictly coupled to tokenizer/parser usage.
