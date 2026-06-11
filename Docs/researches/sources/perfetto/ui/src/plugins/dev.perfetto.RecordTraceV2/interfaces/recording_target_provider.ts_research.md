# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/recording_target_provider.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/recording_target_provider.ts`
- Purpose: contract for discovery providers that enumerate recording targets for one transport.
- Important symbols: `RecordingTargetProvider`, `supportedPlatforms`, `onTargetsChanged`, `listTargets()`, optional `pairNewTarget()`.
- Dependencies/integration: consumed by `RecordingManager`.
- Risks/study notes: interface expects `listTargets(platform)`, but some concrete providers ignore the parameter because their platform is fixed.
