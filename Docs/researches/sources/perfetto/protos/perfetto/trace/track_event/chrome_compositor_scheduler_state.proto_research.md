# Research: sources/perfetto/protos/perfetto/trace/track_event/chrome_compositor_scheduler_state.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_compositor_scheduler_state.proto`
Purpose: rich typed payload mirroring Chrome compositor scheduler JSON state traces. Important symbols: top-level enum `ChromeCompositorSchedulerAction`, `ChromeCompositorSchedulerState`, `ChromeCompositorStateMachine` with `MajorState`/`MinorState`, `BeginFrameArgs`, `BeginImplFrameArgs`, observer/source state, and timing history. Dependency: imports `source_location.proto`. Integration role: optional `TrackEvent.cc_scheduler_state`. Risks/study: very detailed and Chrome-specific; many timestamps are absolute or delta microseconds with comments documenting semantics, so misuse is easy.
