# Research: sources/perfetto/ui/src/plugins/dev.perfetto.AggregateProfiles/types.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.AggregateProfiles/types.ts`
- Purpose: shared types/schema for Aggregate Profiles page state and discovered profiles.
- Important symbols: `AGGREGATE_PROFILES_PAGE_STATE_SCHEMA` validates optional `flamegraphState` and `selectedProfileId`; `AggregateProfilesPageState` is inferred from zod; `AggregateProfile` holds `id`, `displayName`, and `metrics`.
- Dependencies/integration: imports `FLAMEGRAPH_STATE_SCHEMA` from the flamegraph widget and `QueryFlamegraphMetric` typing from query flamegraph support.
- Risks: state schema is permissive and empty-object fallback is common, so callers must handle absent selection/state.
- Study notes: thin but important contract layer for persisted plugin state.
