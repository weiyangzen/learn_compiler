# Research: sources/perfetto/src/trace_processor/trace_reader_registry.h

Source group: `group-007538-cc9150536e7f`
Grouped report: `Docs/researches/groups/group-007538-cc9150536e7f_research.md`

## `sources/perfetto/src/trace_processor/trace_reader_registry.h`
- Purpose: public declaration of the trace-reader registry abstraction.
- Important symbols: template `RegisterTraceReader<Reader>`, `RegisterPluginTraceReader`, `CreateTraceReader`.
- Dependencies: `base::FlatHashMap`, `base::StatusOr`, `TraceType`, forward declarations for reader/context.
- Integration role: lets core code register context-aware reader classes and lets plugins register capturing factories that ignore the creation-time context parameter.
- Risks/study notes: the plugin factory wrapper intentionally hides `TraceProcessorContext*`; plugin readers must capture whatever state they need elsewhere.
