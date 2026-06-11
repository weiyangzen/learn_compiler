# Research: sources/perfetto/src/trace_processor/importers/proto/metadata_minimal_module.h

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/metadata_minimal_module.h`
- Purpose: declares the lightweight metadata importer module.
- Key symbols: `TokenizePacket`, `ParseChromeBenchmarkMetadata`, `ParseChromeMetadataPacket`, `chrome_metadata_count_`.
- Dependencies/integration: requires `PacketSequenceStateGeneration` only for module signature; actual logic is context/metadata tracker based.
- Risks/study notes: no parse-time hook, so all handled fields must be representable during tokenization.
