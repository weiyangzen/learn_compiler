# Research: sources/perfetto/src/trace_processor/importers/common/tracks_internal.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/common/tracks_internal.h`
Purpose: internal type system behind the blueprint API. Defines `BlueprintBase`, `BlueprintT`, dimension/name/unit/description blueprint variants, tuple aliases, and `HashFromBlueprintAndDimensions`.
Dependencies: `FnvHasher`, `StringPool::Id`, tuples/arrays. Risks/study notes: track interning identity includes blueprint type hash seed plus raw dimension values only; if two blueprints collide by type string and identical dimensions, higher-layer code must rely on distinct blueprint type strings.
