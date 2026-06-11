# Research: sources/perfetto/ui/src/plugins/org.kernel.SuspendResumeLatency/index.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.kernel.SuspendResumeLatency/index.ts`
- Purpose: registers a combined Suspend/Resume latency slice track and attaches a custom details panel.
- Important symbols: plugin id `org.kernel.SuspendResumeLatency`, dependencies on thread and trace-processor-track plugins, URI `/suspend_resume_latency`, and `SuspendResumeDetailsPanel`.
- Dependencies: `createTraceProcessorSliceTrack`, `TrackNode`, `SLICE_TRACK_KIND`, thread map from `ThreadPlugin`, and SQL over `track`.
- Integration role: aggregates all `suspend_resume` tracks into one UI track with computed `maxDepth` and custom event drill-down.
- Risk/study note: early exit depends on `trackIds == null`; this assumes the grouped query shape stays stable.
