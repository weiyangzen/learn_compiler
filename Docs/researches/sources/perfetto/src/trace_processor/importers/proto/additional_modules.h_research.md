# Research: sources/perfetto/src/trace_processor/importers/proto/additional_modules.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/additional_modules.h`
- Purpose: declares `RegisterAdditionalModules`.
- Integration role: public hook for wiring full proto-importer module set into a `TraceProcessorContext`.
- Study notes: intentionally tiny, but this function is a high-leverage extension point.
