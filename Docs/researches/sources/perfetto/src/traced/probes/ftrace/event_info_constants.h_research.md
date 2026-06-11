# Research: sources/perfetto/src/traced/probes/ftrace/event_info_constants.h

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/event_info_constants.h`
Defines the core static metadata model: `FtraceFieldType`, `TranslationStrategy`, `Field`, and `Event`. `ToString(FtraceFieldType)` is used for diagnostics, while `Field` carries both raw ftrace ABI metadata (`offset`, `size`, `type`, `name`) and protobuf mapping data (`proto_field_id`, `proto_field_type`, `strategy`). `Event` similarly joins compile-time identity with runtime-resolved ABI pieces like `ftrace_event_id` and `size`. Dependencies are Perfetto logging and protozero schema utilities. Study note: this header is the schema contract shared across static event generation, translation-table construction, parser setup, and unit tests; a lot of other code assumes zero means “not yet resolved.”
