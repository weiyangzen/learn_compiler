# Research: sources/perfetto/src/trace_processor/importers/ftrace/ftrace_module_impl.cc

Source group: `group-007507-fe87a19711e0`
Grouped report: `Docs/researches/groups/group-007507-fe87a19711e0_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_module_impl.cc`
Purpose: concrete ftrace importer module. It wires trace-packet field registration to ftrace tokenization and stats parsing, and connects parsing to shared tracking state.

Important symbols/configuration:
- Members initialized in ctor:
  - `generic_tracker_(context)`
  - `tokenizer_(context, module_context, &generic_tracker_)`
  - `parser_(context, &generic_tracker_)`
- Constructor registers interest in:
  - `TracePacket::kFtraceEventsFieldNumber`
  - `TracePacket::kFtraceStatsFieldNumber`
- `TokenizePacket(...)` dispatches by `field_id`:
  - `kFtraceEventsFieldNumber`: slices the `TraceBlobView` to the raw `ftrace_events` bytes and calls `tokenizer_.TokenizeFtraceBundle(..., std::move(seq_state), decoder.trusted_packet_sequence_id())`
  - `kFtraceStatsFieldNumber`: calls `parser_.ParseFtraceStats(...)`
  - default: `ModuleResult::Ignored()`

Dependencies and integration role:
- Depends on `FtraceTokenizer`, `FtraceParser`, `GenericFtraceTracker`, packet sequence state generation, and `TracePacket` pbzero decoder.
- Acts as the bridge between protobuf packet ingestion and the lower-level ftrace tokenizer/parser pipeline.
- Uses `trusted_packet_sequence_id()` for both bundle tokenization and stats parsing, so sequence context is part of correctness.

Risks:
- Correctness depends on `field_id` matching the registered `TracePacket` field numbers; unregistered/new fields are ignored.
- `packet->slice(ftrace_field.data, ftrace_field.size)` assumes decoder offsets are valid for the backing packet blob.
- Error handling for parsing is not in this `.cc`; only tokenization/stats dispatch happens here.

Study notes:
- The tokenizer/parser split is explicit: tokenization handles bundled raw event bytes, while stats parsing works directly off decoded proto fields.
- Shared `GenericFtraceTracker` suggests both tokenizer and parser contribute to common state or event normalization.
