# Research: sources/perfetto/src/trace_processor/importers/art_hprof/art_hprof_model.h

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_hprof_model.h`
- Purpose: core in-memory model for HPROF entities: `Field`, `Reference`, `ClassDefinition`, and `Object`.
- Important symbols/config: field values and array payloads are `std::variant`-based; `Object` carries raw bytes, parsed fields, pending/static references, root/reachability metadata, decoded string, native size, and optional self-size override.
- Dependencies/integration: shared between builder, resolver, and parser-to-storage population.
- Risks/study notes: `GetArrayData<T>` returns a copy rather than a view; `GetArrayElementCount()` depends on parsed `array_data_`, so raw primitive arrays report zero until resolver processing.
