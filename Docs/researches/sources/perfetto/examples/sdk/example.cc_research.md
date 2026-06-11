# Research: sources/perfetto/examples/sdk/example.cc

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/examples/sdk/example.cc`
Canonical in-process C++ TrackEvent example: initialize tracing, configure a `track_event` session with only the `rendering` category enabled, emit instant/slice/counter events, and write `example.pftrace`. Important APIs are `perfetto::Tracing::Initialize/NewTrace`, `perfetto::TrackEvent::Register/Flush/SetTrackDescriptor`, and the `TRACE_EVENT*`/`TRACE_COUNTER` macros from the category header. Risks are minimal and demo-oriented: blocking sleeps simulate work, config hard-disables all other categories, and the file output path is fixed.
