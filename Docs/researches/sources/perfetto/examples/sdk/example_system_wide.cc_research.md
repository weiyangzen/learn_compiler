# Research: sources/perfetto/examples/sdk/example_system_wide.cc

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/examples/sdk/example_system_wide.cc`
System-wide TrackEvent example that waits for an external tracing session via a `TrackEventSessionObserver`, then emits rendering work once `TrackEvent::IsEnabled()` becomes true. Important symbols are `Observer::OnStart/WaitForTracingStart`, `enable_system_consumer = false`, and the same category macros used by the in-process example. Study note: this code intentionally does not own session start/stop; it is designed to be driven by `perfetto` CLI or UI, which is the main integration distinction.
