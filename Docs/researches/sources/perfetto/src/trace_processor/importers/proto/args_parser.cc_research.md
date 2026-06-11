# Research: sources/perfetto/src/trace_processor/importers/proto/args_parser.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/args_parser.cc`
Implements `ArgsParser`, a `ProtoToArgsParser::Delegate` that interns parsed proto arg keys/values into `TraceStorage` and writes them through `ArgsTracker::BoundInserter`. Important paths are typed `Add*` methods, `AddBytes` base64-encoding raw bytes, `AddJson` delegating to `json::AddJsonValueToArgs`, and `GetInternedMessageView` consulting per-sequence interned state. Dependencies are `TraceStorage`, `ArgsTracker`, `Variadic`, `PacketSequenceStateGeneration`, and JSON helpers. Risk points: `AddJson` hard-fails with `PERFETTO_FATAL` if JSON arrives while `support_json_` is false; bytes are stored as base64 strings, not raw blobs; interned message lookup is nullable if sequence state is absent.
