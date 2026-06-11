# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/index.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/index.ts`
- Purpose: central plugin orchestrating all Chrome scroll-jank models, tracks, commands, and grouped workspace nodes.
- Important symbols: plugin `id`, dependency on `dev.perfetto.SqlModules`, `onTraceLoad()`, helper methods `addTopLevelScrollTrack`, `addEventLatencyTrack`, `addScrollJankV3ScrollTrack`, `addScrollTimelineTrack`, `addScrollTimelineV4Track`, `addVsyncTracks`, `registerShowFrameTimelinesCommand`.
- Dependencies/integration: imports nearly every local model/track helper plus `TrackNode`, `AsyncLazy`, `showModal`, `uuid.v4`.
- Risks/study notes: this is the integration hub. Command-driven frame timeline creation is cached with `AsyncLazy`, but each invocation still creates a new removable UI track URI over the same table.
