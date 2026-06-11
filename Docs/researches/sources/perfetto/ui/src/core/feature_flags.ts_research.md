# Research: sources/perfetto/ui/src/core/feature_flags.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/feature_flags.ts`
- Purpose: persistent feature-flag registry with local overrides.
- Important symbols: internal `Flags` manager, `FlagImpl`, `FlagsForTesting`, and exported singleton `featureFlags`; overrides are stored as `OverrideState.TRUE/FALSE` only.
- Dependencies/integration: uses `zod` to validate persisted override maps and `LocalStorage('perfettoFeatureFlags')` for storage.
- Risks/study notes: dev-only flags are hidden unless hostname is localhost/loopback; invalid persisted data is silently ignored; comments explicitly forbid imports to avoid static initialization order issues.
