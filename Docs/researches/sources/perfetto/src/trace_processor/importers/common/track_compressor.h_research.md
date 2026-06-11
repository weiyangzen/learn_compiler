# Research: sources/perfetto/src/trace_processor/importers/common/track_compressor.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/track_compressor.h`
Declares the generic track compression framework built around blueprint hashes and per-hash `TrackSet`s. Important symbols are `TrackFactory`, `NestingBehaviour`, `SliceBlueprint` wrapper that appends a `track_compressor_idx` dimension, the recommended `InternBegin/End/Scoped` APIs, and the advanced cached-factory path. Integration role is scalable track creation for async/scoped slices while preserving stable grouping via `track_group_idx_state`. Study note: the header comments are essential; this is an optimization/representation layer, not just a convenience wrapper for `TrackTracker`.
