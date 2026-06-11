# Research: sources/perfetto/ui/src/plugins/com.android.AvfVmCpuTimeline/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AvfVmCpuTimeline/index.ts`
- Purpose: identifies likely AVF VM vCPU/vhost threads and lets users add per-UTID sched timeline tracks.
- Key symbols: `validTargets`, `findValidTargets()`, `createTargetVmTrack()`, `selectValidTarget()`, `prepareSelectMessage()`.
- Dependencies: `SliceTrack`, `SourceDataset`, `TrackNode`, `Trace.omnibox`, raw `sched` and `thread` tables.
- Integration role: command-driven diagnostic helper for virtualization traces; auto-adds one default target track and optionally more via `Shift+V`.
- Risks/study notes: detection is name-based (`%vhost%` / `%vcpu%`) and may over/under-match; uses `alert()` for UX/error reporting; details panel is intentionally blank because data is not from `slice`.
