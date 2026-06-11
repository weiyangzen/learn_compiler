# Research: sources/perfetto/src/trace_processor/importers/ftrace/ftrace_module.cc

Source group: `group-007507-fe87a19711e0`
Grouped report: `Docs/researches/groups/group-007507-fe87a19711e0_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_module.cc`
Purpose: base/default implementation of the ftrace importer module interface. It establishes the `FtraceModule` type and provides no-op parse hooks.

Important symbols/configuration:
- `FtraceModule::FtraceModule(ProtoImporterModuleContext*)` just forwards to `ProtoImporterModule`.
- `ParseFtraceEventData`, `ParseInlineSchedSwitch`, `ParseInlineSchedWaking` all intentionally ignore arguments and do nothing.

Dependencies and integration role:
- Depends on common parser payload types from `parser_types.h` and module base infrastructure from `proto_importer_module.h`.
- Serves as a minimal polymorphic base so real implementations can override only the ftrace-specific behavior they need.

Risks:
- If this base implementation is instantiated where parsing is expected, ftrace events will be silently ignored.
- No logging or status reporting in default hooks, so accidental fallback to base behavior may be hard to notice.

Study notes:
- The split between declaration-only hooks here and concrete logic in `ftrace_module_impl.*` suggests the tokenizer/parser pipeline can call through a stable abstract interface.
