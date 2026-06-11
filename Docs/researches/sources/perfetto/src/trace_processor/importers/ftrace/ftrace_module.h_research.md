# Research: sources/perfetto/src/trace_processor/importers/ftrace/ftrace_module.h

Source group: `group-007507-fe87a19711e0`
Grouped report: `Docs/researches/groups/group-007507-fe87a19711e0_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_module.h`
Purpose: declares the ftrace-specific importer module abstraction layered on top of `ProtoImporterModule`.

Important symbols/configuration:
- `class FtraceModule : public ProtoImporterModule`.
- Constructor takes `ProtoImporterModuleContext*`.
- Three `virtual` parse hooks:
  - `ParseFtraceEventData(uint32_t cpu, int64_t ts, const FtraceData&)`
  - `ParseInlineSchedSwitch(...)`
  - `ParseInlineSchedWaking(...)`

Dependencies and integration role:
- Uses `FtraceData`, `InlineSchedSwitch`, and `InlineSchedWaking` from `parser_types.h`.
- Extends the generic proto importer module with callbacks tailored to ftrace token streams and inline fast-path scheduler events.

Risks:
- The interface does not expose return statuses; implementations must handle/log errors internally.
- Methods are `virtual` but not pure virtual, so the no-op base behavior from `.cc` is always available and can mask missing overrides.

Study notes:
- The inline scheduler hooks imply special-case handling for common high-volume events, likely to bypass slower generic decoding.
