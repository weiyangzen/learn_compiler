# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_test_utils.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_test_utils.h`
- Purpose: simple builder utilities for synthetic `ViewCapture` test payloads.
- Important symbols: `View` fluent setters for id/parent/visibility/size; `SnapshotProtoBuilder::Build` serializes a protozero `ViewCapture`.
- Dependencies: protozero heap buffer, ViewCapture pbzero proto.
- Integration role: shared support for tests of view extraction/visibility/rect logic in the winscope importer.
- Risks: helper exposes only a small subset of view fields, so more advanced geometry/alpha/scroll scenarios would need extension.
- Study notes: default ids are sequential starting at `0`, unlike some SurfaceFlinger helpers that start at `1`.
