# Research: sources/perfetto/src/traced/probes/android_game_intervention_list/BUILD.gn

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traced/probes/android_game_intervention_list/BUILD.gn`
- Purpose: build target for the `android.game_interventions` probe plus unittests.
- Integration notes: depends on Android config/trace proto targets and traced probe infrastructure; this is a one-shot file-ingestion probe, not a periodic poller.
