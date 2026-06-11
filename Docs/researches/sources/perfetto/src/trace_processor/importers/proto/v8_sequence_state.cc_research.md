# Research: sources/perfetto/src/trace_processor/importers/proto/v8_sequence_state.cc

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/v8_sequence_state.cc`
Purpose: custom per-sequence interned-data cache for V8 entities. It lazily resolves isolate/script/function/name IIDs into trace-table IDs and caches the results.

Important symbols: `GetOrInsertIsolate`, `GetOrInsertJsFunction`, `GetOrInsertWasmScript`, `GetOrInsertJsScript`, and `GetOrInsertJsFunctionName`; all increment `stats::v8_intern_errors` on missing interned messages. Dependencies: `PacketSequenceStateGeneration`, `V8Tracker`, string encoding utilities, V8 table types. Risks/study notes: function-name decoding supports Latin-1 and UTF-16 LE/BE; failed intern lookups propagate as `std::nullopt`, causing higher-level event drops.
