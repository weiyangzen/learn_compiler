# Research: sources/perfetto/protos/perfetto/trace/track_event/source_location.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/source_location.proto`
Purpose: defines interned source-location messages for arbitrary trace annotations. Important symbols: `UnsymbolizedSourceLocation` and `SourceLocation`. Integration role: used by TrackEvent typed args, debug annotations, and compositor scheduler state. Risks/study: comments distinguish symbolized source locations from profiling `Frame`s and note unsymbolized mapping/rel_pc representation.
