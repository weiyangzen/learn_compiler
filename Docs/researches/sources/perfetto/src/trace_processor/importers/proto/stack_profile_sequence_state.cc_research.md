# Research: sources/perfetto/src/trace_processor/importers/proto/stack_profile_sequence_state.cc

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/stack_profile_sequence_state.cc`
Custom per-sequence state for stack/profile interned data: it resolves interned mappings, build IDs, paths, frames, and callstacks into `MappingTracker` and `StackProfileTracker` objects, with caches keyed by `(optional upid, iid)`. Important behaviors include special handling for “magical” kernel mappings, dummy mappings for frames with `mapping_id == 0`, skipping cache for jitted mappings, and stats increments for missing interned IDs instead of hard failure. Integration-wise this hangs off `PacketSequenceStateGeneration` and is used by importers that need callsite/frame resolution; risks are partial symbolization on missing interned data and compatibility-driven fallback behavior that can mask malformed traces.
