# Research: sources/perfetto/src/trace_processor/importers/common/tracks.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/common/tracks.h`
Purpose: public blueprint-construction DSL for slice/counter tracks plus helper constructors for dimensions, names, units, and descriptions. Key APIs are `SliceBlueprint`, `CounterBlueprint`, `DimensionBlueprints`, `Dimensions`, and the `*Blueprint`/`Dynamic*` helper functions.
Integration: this is the user-facing layer consumed by importers and `TrackTracker` templates. Risks/study notes: compile-time ergonomics are strong, but many runtime invariants are only documented, not enforced here; the dimension-count static assertions currently contradict the “at most 8” comments.
