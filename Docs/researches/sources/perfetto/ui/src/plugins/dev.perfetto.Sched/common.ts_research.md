# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Sched/common.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Sched/common.ts`
Purpose: shared scheduler-plugin constants and thread-state color mapping. Important symbols: `CPU_SLICE_URI_PREFIX`, `uriForSchedTrack()`, and `colorForThreadState()`. Dependencies/integration: reused by sched overlays/aggregators/tracks to keep URIs and semantic colors consistent. Risks/study notes: the color mapping is string-based and therefore sensitive to any future changes in human-readable state labels.
