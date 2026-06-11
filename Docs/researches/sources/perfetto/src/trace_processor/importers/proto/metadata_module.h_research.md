# Research: sources/perfetto/src/trace_processor/importers/proto/metadata_module.h

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/metadata_module.h`
- Purpose: declares the fuller metadata importer with tokenization, parse-time trigger handling, and trace-config ingestion.
- Key symbols: `TraceTriggerPacketType`, parse helpers, cached string ids for trigger args.
- Dependencies/integration: part of proto importer module stack and tied to trace-config parsing.
- Risks/study notes: module maintains state (`trace_trigger_packet_type_`) across packets to decide precedence of trigger metadata.
