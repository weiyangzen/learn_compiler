# Research: sources/perfetto/src/trace_processor/importers/common/jit_cache.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/jit_cache.h`
Declares the JIT cache abstraction and its nested `JittedFunction`/`FrameKey` state. Important symbols are `SourceLocation`, `LoadCode`, `MoveCode`, `InternFrame`, `CreateMapping`, and the per-function `interned_frames_` map keyed by mapping-plus-relative-PC. Integration role is making moving JIT code compatible with Perfetto’s otherwise static mapping/frame model. Study note: the comments explain why `MappingTracker` delegates frame creation for jitted ranges instead of owning relocation logic itself.
