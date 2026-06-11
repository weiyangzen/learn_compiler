# Research: sources/perfetto/src/trace_processor/importers/ftrace/generic_ftrace_tracker.h

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/generic_ftrace_tracker.h`
- Purpose: type definitions and API for dynamic/generic ftrace event support between tokenizer and parser.
- Important symbols: `kGenericEvtProtoMinPbFieldId` defines the reserved field-id range; `GenericField` and `GenericEvent` capture runtime schema; `KernelTrackEvent` stores the matched template needed for later interpretation.
- Dependencies/integration: uses `base::FlatHashMap` keyed by ftrace proto field id and reuses `protozero::ProtoDecoder` for later payload inspection.
- Risks/study notes: `GetEvent` can return `nullptr`; callers must treat missing descriptors as malformed trace state rather than guaranteed absence.
