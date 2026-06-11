# Research: sources/perfetto/protos/perfetto/config/android/android_game_intervention_list_config.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/config/android/android_game_intervention_list_config.proto`
- Purpose: config schema for collecting game modes/interventions on Android.
- Important symbols: repeated `package_name_filter`.
- Integration role: narrows emitted package coverage for this data source.
- Risks: exact-match filtering only; empty list means capture all packages.
