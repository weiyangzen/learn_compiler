# Research: sources/perfetto/src/trace_processor/importers/art_hprof/art_heap_graph.h

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_heap_graph.h`
- Purpose: lightweight owning container for parsed HPROF heap graph data before storage population.
- Important symbols: maps of `objects_`, `classes_`, `strings_`, timestamp, and `GetRootTypeName`; move-only semantics avoid accidental graph copies.
- Dependencies/integration: stores `Object`, `ClassDefinition`, and `StringId` values produced by the builder/resolver and consumed by `ArtHprofParser`.
- Risks/study notes: `heap_id_to_name_` exists but is unused in visible code; `GetRootTypeName` covers known enum values and falls back to `"UNKNOWN"`.
