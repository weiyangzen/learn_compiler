# Research: sources/perfetto/ui/src/plugins/dev.perfetto.CpuProfile/cpu_profile_track.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.CpuProfile/cpu_profile_track.ts`
- Purpose: small adapter that configures the generic profiling-track factory for CPU profile stack samples.
- Important symbols: exported `createCpuProfileTrack`; `SourceDataset` over `cpu_profile_stack_sample`; `callsiteQuery` restricted by exact timestamp and `utid`.
- Dependencies/integration: delegates to `createProfilingTrack` in `profiling_track.ts` and uses `FlamegraphState` persistence hooks from the caller.
- Risks: sample details panel fetches by exact `ts` and `utid`, so duplicate samples at the same timestamp are intentionally aggregated only through the downstream callsite query.
- Study notes: this file demonstrates the intended reuse shape for the generic profiling-track infrastructure.
