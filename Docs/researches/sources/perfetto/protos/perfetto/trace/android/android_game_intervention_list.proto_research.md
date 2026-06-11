# Research: sources/perfetto/protos/perfetto/trace/android/android_game_intervention_list.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/android_game_intervention_list.proto`
Purpose: records parsed game mode interventions. Key symbols: `AndroidGameInterventionList`, `GamePackageInfo`, `GameModeInfo`, and parse/read error flags. Dependencies: self-contained. Integration role: trace-side snapshot of package-specific game tuning state. Risks/study: `parse_error` and `read_error` make partial snapshots possible; `resolution_downscale`/`fps` are floats and may need tolerant comparison.
