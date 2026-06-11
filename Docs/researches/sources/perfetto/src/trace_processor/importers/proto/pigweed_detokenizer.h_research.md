# Research: sources/perfetto/src/trace_processor/importers/proto/pigweed_detokenizer.h

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/pigweed_detokenizer.h`
- Purpose: declares the Pigweed detokenization model: parsed format strings, detokenized outputs, and token-database loader.
- Key symbols: `ArgType`, `Arg`, `FormatString`, `DetokenizedString`, `PigweedDetokenizer`, `CreateDetokenizer`.
- Dependencies/integration: intended as a reusable helper for modules parsing Pigweed-tokenized payloads.
- Risks/study notes: `DetokenizedString` preserves both raw typed args and preformatted string fragments, which is useful for downstream structured extraction.
