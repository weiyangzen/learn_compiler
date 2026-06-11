# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Chaos/index.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Chaos/index.ts`
- Purpose: developer chaos-testing plugin that intentionally triggers crashes, invalid queries, bad debug tracks, and never-ending tasks.
- Important symbols: commands `CrashNow`, `CrashNowQuery`, `AddCrashingDebugTrack`, and `StartIndefiniteTask`.
- Dependencies/integration: app/trace command registries, `addDebugSliceTrack`, and `taskTracker`.
- Risks: all behavior is intentionally disruptive; useful only in debug/dev environments.
- Study notes: serves as a failure-injection harness for UI robustness and error-path testing.
