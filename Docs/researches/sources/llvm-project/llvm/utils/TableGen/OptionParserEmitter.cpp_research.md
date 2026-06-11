# Research: sources/llvm-project/llvm/utils/TableGen/OptionParserEmitter.cpp

Source group: `group-007283-8c4f98be7ae5`
Grouped report: `Docs/researches/groups/group-007283-8c4f98be7ae5_research.md`

## `sources/llvm-project/llvm/utils/TableGen/OptionParserEmitter.cpp`
- Purpose: `-gen-opt-parser-defs` backend that emits `OptTable`-style option metadata, string tables, prefix/subcommand tables, completion values, and marshalling metadata.
- Important symbols/configuration: helpers `getOptionName()`, `getOptionPrefixedName()`, `writeStrTableOffset()`, `writeCstring()`, `emitHelpTextsForVariants()`; `MarshallingInfo` encapsulates `OPTION_WITH_MARSHALLING` emission, enum-value tables, and normalized/default/implied-value behavior.
- Dependencies: `Common/OptEmitter.h`, `llvm::opt::OptTable`, `StringToOffsetTable`, record sorting via `IsOptionRecordsLess`, `InterleavedRange`.
- Integration role: emits macro-guarded sections such as `OPTTABLE_STR_TABLE_CODE`, `OPTTABLE_PREFIXES_TABLE_CODE`, `OPTTABLE_SUBCOMMAND_IDS_TABLE_CODE`, `OPTTABLE_VALUES_CODE`, `OPTION`, per-option marshalling macros, `SIMPLE_ENUM_VALUE_TABLE`, and `OPTTABLE_SUBCOMMANDS_CODE`.
- Risks: visibility-help storage is hard-capped by asserts; `Values` parsing is simple comma splitting with no escaping model; marshalling requires consistent `KeyPath`/`DefaultValue`/`ValueMerger` setup; normalized value counts must match parsed value counts.
- Study notes: options are sorted for parser emission, then marshalling-capable options are re-sorted back to original record ID order to preserve dependency topology; group flags/visibility are merged directly into each option’s emitted flags.
