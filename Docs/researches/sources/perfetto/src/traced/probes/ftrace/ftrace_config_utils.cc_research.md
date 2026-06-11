# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_config_utils.cc

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_config_utils.cc`
Implements config validation helpers. `RequiresAtrace(...)` is a simple predicate; `ValidConfig(...)` rejects ftrace event names, atrace categories, and app names containing control characters or malformed `/` and `*` placement. Dependencies are minimal: generated `FtraceConfig` plus logging. Integration role: `FtraceController::AddDataSource` calls this as an early guard before any tracefs mutation. Risk: validation is syntactic only; semantically invalid but printable names still pass and may fail later during muxer/tracefs lookup.
