# Research: sources/perfetto/src/trace_processor/util/glob.h

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/glob.h`
Purpose: declares the preprocessed glob matcher and documents the non-backtracking segment-based algorithm. Important API is `GlobMatcher::FromPattern`, `Matches`, and `IsEquality`; internals are `Segment`, stack-optimized `SmallVector`, and fast/slow paths for prefix/suffix/find. Integration role: reusable pattern matcher tuned for repeated evaluation of the same pattern. Study note: the class owns the copied pattern buffer because `segments_` store `StringView`s into it, so post-construction mutation would be unsafe and is explicitly forbidden.
