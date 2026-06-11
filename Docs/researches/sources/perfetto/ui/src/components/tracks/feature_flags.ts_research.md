# Research: sources/perfetto/ui/src/components/tracks/feature_flags.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/tracks/feature_flags.ts`
- Purpose: defines the `trackBackgroundDataLoading` feature flag used by track data loaders.
- Important symbols: `CHUNKED_TASK_BACKGROUND_PRIORITY`.
- Dependencies/integration: plugs into `core/feature_flags` and is consumed by `counter_track.ts`.
- Risks/study notes: default is `false`, so background loading is opt-in.
