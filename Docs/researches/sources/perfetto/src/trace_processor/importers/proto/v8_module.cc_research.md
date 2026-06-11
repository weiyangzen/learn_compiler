# Research: sources/perfetto/src/trace_processor/importers/proto/v8_module.cc

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/v8_module.cc`
Purpose: parser-side module for V8 code-load packets. It registers V8-related `TracePacket` fields but leaves tokenization as ignored, doing all work in `ParseTracePacketData`.

Important symbols/configuration: `ParseTracePacketData` dispatches JS/Internal/Wasm/RegExp code loads and code moves; `GetUtid` resolves execution thread from explicit `tid` or `TracePacketDefaults.v8_code_defaults.tid`, using an isolate-to-pid cache; `GetDefaultTid` increments `stats::v8_no_defaults` on missing defaults. Dependencies: `V8SequenceState`, `V8Tracker`, `ProcessTracker`, stats/storage tables. Risks/study notes: any V8 code packet without explicit TID and without defaults is silently dropped after stats accounting.
