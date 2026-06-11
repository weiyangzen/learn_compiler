# Research: sources/perfetto/src/traced/probes/android_game_intervention_list/android_game_intervention_list_data_source.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traced/probes/android_game_intervention_list/android_game_intervention_list_data_source.cc`
- Purpose: reads `/data/system/game_mode_intervention.list`, optionally filters packages from config, parses tab-separated package/game-mode/intervention data, and writes one `AndroidGameInterventionList` packet.
- Important symbols: `ParseAndroidGameInterventionListStream`, `ParseAndroidGameInterventionListLine`, and descriptor name `android.game_interventions`; errors set `read_error`/`parse_error` bits on the packet.
- Risk/study notes: parsing is manual and brittle around malformed/oversized lines, fixed field positions, and string-to-number conversion; unknown intervention keys are ignored rather than surfaced.
