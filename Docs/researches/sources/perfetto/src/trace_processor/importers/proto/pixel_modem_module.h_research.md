# Research: sources/perfetto/src/trace_processor/importers/proto/pixel_modem_module.h

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/pixel_modem_module.h`
- Purpose: declares the Pixel modem importer module and owns the parser instance.
- Key symbols: `TokenizePacket`, `ParseTracePacketData`, `parser_`, `context_`.
- Dependencies/integration: standard `ProtoImporterModule` integration with packet-sequence state signatures.
- Risks/study notes: module correctness depends on the tokenization guarantee that parse-time packets contain exactly one modem event.
