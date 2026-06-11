# Research: sources/perfetto/include/perfetto/public/protos/trace/track_event/track_descriptor.pzc.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/public/protos/trace/track_event/track_descriptor.pzc.h`
Generated C schema for `TrackDescriptor`, the metadata packet describing tracks in Perfetto traces. Key fields are `uuid`, `parent_uuid`, naming fields (`name`, `static_name`, `atrace_name`, `description`), typed subdescriptors (`process`, `thread`, `counter`, Chrome-specific descriptors), and ordering/merge enums controlling UI grouping semantics. It depends on forward-declared descriptor messages and is integrated by public C helpers like `PerfettoTeNamedTrackFillDesc` and `PerfettoTeCounterTrackFillDesc`. Risk is mostly semantic: merge behavior and child ordering are consumer-facing metadata, so wrong values won’t break parsing but will distort track identity/presentation.
