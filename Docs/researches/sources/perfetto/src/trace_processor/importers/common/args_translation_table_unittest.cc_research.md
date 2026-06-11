# Research: sources/perfetto/src/trace_processor/importers/common/args_translation_table_unittest.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/args_translation_table_unittest.cc`
Purpose: verifies translation rule registration and rule-detection behavior.

Important symbols/configuration:
- Tests direct hash-to-name translation for histogram, user event, performance mark site/mark, and study hashes.
- Covers deobfuscated class lookup via `DeobfuscationMappingTable`.
- `NeedsTranslation` tests both positive and negative cases, including type mismatch and `flat_key`-based class-name matching.

Dependencies/integration:
- Uses only `TraceStorage` plus `ArgsTranslationTable`/`DeobfuscationMappingTable`.

Risks/study notes:
- Tests validate contract that some rules match by `key`, others by `flat_key`.
- No end-to-end `TranslateArgs` coverage here; behavior of emitted fallback args and Mojo translation is not exercised in this visible subset.
