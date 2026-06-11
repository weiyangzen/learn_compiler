# Research: sources/perfetto/src/trace_processor/importers/ftrace/drm_tracker.cc

Source group: `group-007506-47b39bdd4529`
Grouped report: `Docs/researches/groups/group-007506-47b39bdd4529_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/drm_tracker.cc`
- Purpose: implements ftrace parsing for DRM-related events: vblank signaling, DRM scheduler jobs, DMA fence lifetimes, and DMA fence waits.
- Important symbols and behavior:
  - `ParseDrm(...)`: dispatches on `FtraceEvent` field number and decodes specific protobuf-zero event payloads.
  - Track blueprints:
    - `kVblankBlueprint` creates per-CRTC slice tracks named `vblank-%u`.
    - `kSchedRingBlueprint` creates scheduler ring tracks named `sched-<ring>`.
    - `kFenceBlueprint` creates fence timeline tracks named `fence-<timeline>-<context>`.
  - Vblank: `DrmVblankEvent` / `DrmVblankEventDelivered` create scoped instant-like slices with seqno args.
  - Scheduler jobs:
    - `DrmSchedJobQueue` adds a thread-track queue slice and records outgoing slice ID.
    - `DrmSchedJobRun` appends to ring queue and begins a ring slice if idle.
    - `DrmSchedJobDone` ends current ring slice and advances queued/running jobs.
    - `BeginSchedRingSlice` links queue slice to run slice via `FlowTracker`.
  - DMA fences:
    - `DmaFenceInit` and `DmaFenceEmit` begin timeline slices, with `emit` taking precedence when available.
    - `DmaFenceSignaled` ends the oldest eligible pending fence slice.
    - `DmaFenceWaitStart/End` create per-thread wait slices.
- Dependencies:
  - Protobuf-zero decoders for DRM/DMA fence/gpu scheduler ftrace events.
  - `ProcessTracker`, `TrackTracker`, `SliceTracker`, `FlowTracker`, `tracks::*` blueprint APIs, `TraceStorage`, `Variadic`.
- Integration role: bridges DRM kernel tracepoints into dedicated logical tracks rather than only thread tracks, improving visualization of GPU/display pipelines and fence dependencies.
- Risks:
  - `ParseDrm` hard-fails unexpected field IDs with `PERFETTO_DFATAL`.
  - Fence ordering assumes monotonic pending queues; out-of-order or missing signal events are mostly ignored.
  - Unbound timelines are intentionally dropped, which reduces noise but also drops potentially relevant container-fence activity.
  - `DmaFenceWaitEnd` ends the current thread slice generically; correctness depends on no conflicting open slice on the same thread track.
- Study notes:
  - There is explicit Linux-version adaptation: job identity uses local/global IDs before Linux 6.17 and fence IDs since 6.17.
  - `DmaFenceEmit` can retroactively invalidate prior `dma_fence_init`-based tracking by closing and clearing pending state once a richer signal source appears.
