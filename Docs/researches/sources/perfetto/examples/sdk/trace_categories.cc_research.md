# Research: sources/perfetto/examples/sdk/trace_categories.cc

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/examples/sdk/trace_categories.cc`
One-purpose TU that instantiates reserved static storage for the categories declared in the header via `PERFETTO_TRACK_EVENT_STATIC_STORAGE()`. It depends entirely on `trace_categories.h` and is required to satisfy the TrackEvent macro ABI. Risk is low but important: omitting this file would break category storage/linkage for the examples.
