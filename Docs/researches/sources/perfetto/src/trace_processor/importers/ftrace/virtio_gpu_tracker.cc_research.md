# Research: sources/perfetto/src/trace_processor/importers/ftrace/virtio_gpu_tracker.cc

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/virtio_gpu_tracker.cc`
- Purpose: turns virtio-gpu command queue/response events into queue-depth counters, per-seqno slices, and response latency counters.
- Important symbols: local `virtio_gpu_ctrl_type` enum plus `virtio_gpu_ctrl_name` translate command ids to display names; `VirtioGpuQueue` manages per-queue counters and seqno start timestamps; `HandleCmdQueue` begins a compressed slice and records latency start only for unfenced commands, while `HandleCmdResponse` ends the slice and emits latency.
- Dependencies/integration: uses `TrackCompressor`, `TrackTracker`, `SliceTracker`, `EventTracker`, and pbzero `virtio_gpu` events. Top-level tracker owns separate `"Control"` and `"Cursor"` queue handlers and dispatches by payload `name()`.
- Risks/study notes: unknown command ids yield empty slice names. Fenced commands intentionally skip latency accounting, so queue visualization and latency series cover different subsets.
