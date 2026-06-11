# Research: sources/perfetto/src/tracing/track_event_state_tracker.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/track_event_state_tracker.cc`
Stateful decoder for trace packets into higher-level track-event callbacks. It maintains per-sequence incremental state (interned names/categories, default track, clocks, open slice stack), updates it from packet metadata, reconstructs timestamps/durations, and notifies a `Delegate`; key risks are sequence ordering assumptions, partial support (`COUNTER` ignored), and careful handling of incremental-state resets while slices are open.
