# Research: sources/perfetto/ui/src/plugins/dev.perfetto.ProcessSummary/group_summary_track.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.ProcessSummary/group_summary_track.ts`
Purpose: custom renderer for process/thread summary tracks that either summarize sched slices across CPUs or summarize top-level child slice tracks. Important symbols are `GroupSummaryTrack`, `SLICE_TRACK_SUMMARY_KIND`, `Data`, `Config`, `computeHover()`, mipmap table creation helpers, and the `QuerySlot`/`BufferedBounds` pipeline. Dependencies are substantial: checkerboarding, query cancellation infra, virtual/materalized table helpers, thread metadata, colorizers, renderer `drawSlices`, and intrinsic SQL table `__intrinsic_slice_mipmap`. Integration role: `ProcessSummary` registers this renderer per process/thread group so the workspace gets a compact summary track with hover-driven thread/process highlighting. Risks/study notes: slice-mode only inspects up to 8 child slice tracks and only `depth = 0`, so it is intentionally lossy. Data fetch requires power-of-two resolution and aggressively caches/reuses buffers; correctness depends on stable query slot invalidation and buffered bounds updates.
