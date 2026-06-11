# Research: sources/perfetto/src/trace_processor/importers/proto/pixel_modem_parser.h

Source group: `group-007515-82c9442b31b7`
Grouped report: `Docs/researches/groups/group-007515-82c9442b31b7_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/pixel_modem_parser.h`
- Purpose: declares the small parser wrapper for Pixel modem events.
- Key symbols: `PixelModemParser`, `SetDatabase`, `ParseEvent`, stored `TraceProcessorContext*`, `pigweed::PigweedDetokenizer`, and four interned `StringId` fields for common args.
- Dependencies/integration: ties modem parsing to trace-processor storage and sequence-independent event emission; no ownership of `context_`, so lifecycle is external.
- Risks/study notes: the interface is intentionally thin; correctness depends on callers setting the database before parsing real events.
