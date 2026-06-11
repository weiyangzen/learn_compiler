# Research: sources/perfetto/ui/src/plugins/dev.perfetto.CpuFreq/index.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.CpuFreq/index.ts`
- Purpose: discovers CPU frequency and matching idle tracks, computes global max frequency, and registers one `CpuFreqTrack` per CPU under a “CPU Frequency” group.
- Important symbols: two SQL queries for track discovery and maximum frequency; `CpuFreqTrack` instantiation with `freqTrackId`, optional `idleTrackId`, and global `maximumValue`.
- Dependencies/integration: depends on `cpu_counter_track`, `counter`, `_counter_track_summary`, `CpuFreqTrack`, `TrackNode`, `Cpu`, and documentation link widget helpers.
- Behavior: groups all frequency tracks in a summary node with `sortOrder: -40`; description links to Perfetto CPU frequency docs.
- Risks: global max frequency forces all tracks to share the same y-scale, which aids comparison but can flatten low-range traces; no plugin dependency declaration, so it assumes required tables are present directly.
- Study notes: plugin is simple because the renderer file owns nearly all complexity.
