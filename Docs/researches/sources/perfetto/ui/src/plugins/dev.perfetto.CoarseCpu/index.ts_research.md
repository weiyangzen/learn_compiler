# Research: sources/perfetto/ui/src/plugins/dev.perfetto.CoarseCpu/index.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.CoarseCpu/index.ts`
- Purpose: registers coarse `/proc/stat` CPU time counter tracks grouped by metric under the standard CPU group.
- Important symbols: `METRICS` maps `cpustat_key` values to display names, sort order, and help blurbs; `renderDescription` links to the `proc_stat(5)` man page; plugin declares dependencies on `StandardGroupsPlugin` and `TraceProcessorTrackPlugin`.
- Dependencies/integration: queries `counter_track`, `_counter_track_summary`, and `cpu`; creates `TraceProcessorCounterTrack` renderers; inserts tracks into the standard CPU workspace group.
- Behavior: groups all tracks for a metric under a summary `TrackNode`, names per-CPU tracks with the `Cpu` formatter, and renders counters in `delta` mode.
- Risks: `assertExists(METRICS[metric])` will throw if trace data contains an unexpected `cpustat_key`; SQL depends on `viz.summary.counters` module availability.
- Study notes: this is a derived-track plugin rather than a custom renderer; most logic is around discovery and grouping.
