# Research: sources/perfetto/src/trace_processor/importers/common/process_track_translation_table.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/process_track_translation_table.h`
Implements a tiny name-deobfuscation table for process-scoped track names. `TranslateName` returns identity on miss, while `AddNameTranslationRule` interns both raw and translated names into storage. Integration role is feeding deobfuscated names to track creation, notably in `TrackCompressor`. Risk is last-write-wins overwriting of translation rules and no provenance tracking.
