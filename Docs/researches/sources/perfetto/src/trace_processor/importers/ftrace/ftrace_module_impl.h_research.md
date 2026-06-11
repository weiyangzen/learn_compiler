# Research: sources/perfetto/src/trace_processor/importers/ftrace/ftrace_module_impl.h

Source group: `group-007507-fe87a19711e0`
Grouped report: `Docs/researches/groups/group-007507-fe87a19711e0_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_module_impl.h`
Purpose: declares the concrete ftrace importer implementation and inlines the event-parse callbacks that forward into `FtraceParser` with logging on failure.

Important symbols/configuration:
- `class FtraceModuleImpl : public FtraceModule`
- Constructor takes both `ProtoImporterModuleContext*` and `TraceProcessorContext*`.
- Overrides:
  - `TokenizePacket(...)`
  - `ParseFtraceEventData(...)`
  - `ParseInlineSchedSwitch(...)`
  - `ParseInlineSchedWaking(...)`
- Inline parse overrides call parser methods and log non-OK `base::Status` via `PERFETTO_ELOG("%s", res.message().c_str())`.
- Private state:
  - `GenericFtraceTracker generic_tracker_;`
  - `FtraceTokenizer tokenizer_;`
  - `FtraceParser parser_;`

Dependencies and integration role:
- Pulls in logging/status support, ref-counted sequence state, parser/tokenizer/tracker types, and proto importer base APIs.
- Encapsulates the full ftrace import stack needed by the proto importer framework.

Risks:
- Parse failures are only logged, not propagated, so callers may continue after partial data loss.
- Member ordering matters: `generic_tracker_` must exist before `tokenizer_` and `parser_` because both receive its address.
- Inline definitions in the header increase coupling to `FtraceParser` and logging headers.

Study notes:
- The design centralizes parser error policy here: tokenizer dispatch returns `ModuleResult`, but per-event parse hooks convert parser failures into logs rather than control-flow failures.
- This file shows the intended ownership model: one module instance owns one tracker, one tokenizer, and one parser for coordinated ftrace import.
