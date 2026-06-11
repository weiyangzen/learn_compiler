# Research: sources/perfetto/protos/perfetto/trace/interned_data/BUILD.gn

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/interned_data/BUILD.gn`
GN target for the shared interned-data schema. It depends on Android, Chrome, GPU, profiling, and track-event proto targets, reflecting that `interned_data.proto` aggregates interned entities across many domains. This build target is foundational for many other trace packages.
