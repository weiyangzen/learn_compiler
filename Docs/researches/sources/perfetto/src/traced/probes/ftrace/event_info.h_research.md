# Research: sources/perfetto/src/traced/probes/ftrace/event_info.h

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/event_info.h`
Declares `GetStaticEventInfo()`, which returns compile-time `Event` metadata used to decode raw ftrace records into `FtraceEvent` protobuf fields. The comments define the contract: event/group names and protobuf field IDs/types must be populated, while runtime ABI-dependent fields stay zeroed. Its only direct dependency is [`event_info_constants.h`](sources/perfetto/src/traced/probes/ftrace/event_info_constants.h), so this header is the narrow API boundary between generated/static event descriptions and later runtime table construction. Integration-wise, this feeds `ProtoTranslationTable::Create(...)` in the controller and frozen-reader paths. Risk: callers rely on the documented zero-initialization convention, so any generator/manual implementation drift would break downstream validation or runtime completion logic.
