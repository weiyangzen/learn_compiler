# Research: sources/perfetto/ui/src/plugins/com.android.GpuWorkPeriod/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.GpuWorkPeriod/index.ts`
- Purpose: discovers Android GPU work-period tracks and groups them by GPU with per-package child slice tracks.
- Key symbols: plugin `onTraceLoad()` loop over `android_gpu_work_period_track`.
- Dependencies: stdlib module `android.gpu.work_period`, `SliceTrack.createMaterialized`, `SourceDataset`, `TrackNode`, `SLICE_TRACK_KIND`.
- Integration role: converts module-provided work-period track metadata into visible UI tracks under `GPU Work Period (GPU N)` groups.
- Risks/study notes: package naming collapses multi-package UIDs to `UID <uid>`; each child track queries `slice` directly by discovered `trackId`; no custom details panel or coloring is added.
