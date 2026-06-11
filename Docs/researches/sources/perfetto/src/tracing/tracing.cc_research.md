# Research: sources/perfetto/src/tracing/tracing.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/tracing.cc`
Top-level tracing runtime control: initialization, shutdown/reset, session creation, startup tracing, trigger activation, and blocking wrappers over async session APIs. Key state is global `g_was_initialized` guarded by `InitializedMutex`; integration depends on `TracingMuxerImpl`, `TrackRegistry`, `TrackEventInternal`, and wait primitives, with risks around process-global state and correct one-time init semantics.
