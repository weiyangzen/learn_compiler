# Research: sources/perfetto/src/traced/probes/android_game_intervention_list/android_game_intervention_list_unittest.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traced/probes/android_game_intervention_list/android_game_intervention_list_unittest.cc`
- Purpose: validates parsing of synthetic intervention-list content with a non-empty package filter.
- Study notes: good reference for expected file format and protobuf mapping; coverage here is happy-path filtering and value extraction, not malformed-line recovery.
