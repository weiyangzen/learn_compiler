# Research: sources/perfetto/protos/perfetto/trace/gpu/BUILD.gn

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/gpu/BUILD.gn`
GN package for GPU trace protos plus two extension-descriptor targets. Main target depends on `../../common`; extra targets generate extension-only descriptors for `TrackEvent` and `InternedData`, using `exclude_imports = true` and restricted generator visibility. Study note: this build file is central to descriptor generation for trace-processor importers.
