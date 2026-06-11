# Research: sources/perfetto/src/traced/probes/ftrace/event_info_constants.cc

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/event_info_constants.cc`
Implements shared static field metadata and the ftrace-to-proto type conversion matrix. `GetStaticCommonFieldsInfo()` constructs `Field` entries for `common_pid` and `common_flags` using `protos::pbzero::FtraceEvent` field numbers; `SetTranslationStrategy(...)` is effectively the central ABI conversion whitelist from `FtraceFieldType` to `ProtoSchemaType`. Dependencies are `event_info_constants.h` and generated `ftrace_event.pbzero.h`. Integration role: `ProtoTranslationTable` can only serialize fields whose pair maps through this function, so this file defines what event field shapes are representable. Main risk is maintenance drift: adding a new `FtraceFieldType` or proto shape without updating this chain silently causes unsupported mappings and only logs a debug message before returning `false`.
