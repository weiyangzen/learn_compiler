# Research: sources/perfetto/ui/src/public/feature_flag.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/feature_flag.ts`
- Purpose: public API for boolean feature flags and override state.
- Important symbols: `FeatureFlagManager`, `FlagSettings`, `Flag`, `OverrideState`.
- Integration role: lets core/plugins register flags and inspect/reset persisted overrides.
- Risk/study note: API is boolean-only; richer flag types would need a new surface.
