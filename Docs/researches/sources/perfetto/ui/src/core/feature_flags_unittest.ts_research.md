# Research: sources/perfetto/ui/src/core/feature_flags_unittest.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/feature_flags_unittest.ts`
- Purpose: verifies flag registration, duplicate rejection, override persistence/reset, and corrupt-store handling.
- Important symbols: `TestFlagStore` mock and `FlagsForTesting`.
- Dependencies/integration: covers only storage/override semantics, not UI exposure.
- Risks/study notes: persistence test shows saved override state wins over new default values/descriptions on reload.
