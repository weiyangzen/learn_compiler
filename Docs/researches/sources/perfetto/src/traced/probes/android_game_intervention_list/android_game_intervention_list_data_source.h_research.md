# Research: sources/perfetto/src/traced/probes/android_game_intervention_list/android_game_intervention_list_data_source.h

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traced/probes/android_game_intervention_list/android_game_intervention_list_data_source.h`
- Purpose: declares the data source plus parse helpers that are directly unit-tested.
- Integration notes: header exposes only package-name filtering and parse entrypoints; runtime behavior is single-shot `Start()` plus immediate `Flush()` callback completion.
