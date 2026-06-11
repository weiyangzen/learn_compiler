# Research: sources/perfetto/src/trace_processor/importers/common/slice_translation_table.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/slice_translation_table.h`
Defines a simple raw-name to deobfuscated-name map for slice names, backed by interned `StringId`s. `TranslateName` is identity on miss and `AddNameTranslationRule` interns both sides. Integration role is pre-insert name normalization inside `SliceTracker`. Risk/study note: translation is global within the storage, with no namespaceing per producer.
