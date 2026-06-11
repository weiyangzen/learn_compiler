# Research: sources/perfetto/protos/perfetto/trace/android/protolog.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/protolog.proto`
Purpose: structured ProtoLog entries and viewer config metadata. Key symbols: `ProtoLogMessage`, `ProtoLogViewerConfig.MessageData`, `Group`; uses fixed64 `message_id`, interned string param IDs, optional stacktrace IID, and imported `ProtoLogLevel`. Dependencies: `protos/perfetto/common/protolog_common.proto`. Integration role: allows logs and their decoding tables to travel separately. Risks/study: actual message reconstruction depends on external/interned lookup tables; comments indicate optional stacktrace collection.
