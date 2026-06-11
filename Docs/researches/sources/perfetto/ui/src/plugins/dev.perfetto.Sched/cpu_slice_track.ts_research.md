# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Sched/cpu_slice_track.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Sched/cpu_slice_track.ts`
Purpose: creates the per-CPU sched slice timeline track. Important symbols: `createCpuSliceTrack()`, `CPU_SLICE_SCHEMA`, `sliceName()`, `sliceSubtitle()`, `slicePattern()`, `onUpdatedSlices()`, and `SchedSliceDetailsPanel`. Dependencies/integration: built on `SliceTrack`, filtered by `ucpu`, colored from thread metadata, and registered by the Sched plugin under CPU Scheduling. Risks/study notes: hover highlighting relies on timeline-global `hoveredUtid`/`hoveredPid`; process ID `0` is used as a sentinel for missing process data and is treated specially in naming/subtitle logic.
