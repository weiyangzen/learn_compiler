# Research: sources/perfetto/src/trace_processor/plugins/time_functions/BUILD.gn

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/time_functions/BUILD.gn`
Purpose: build rule for time-related SQL functions and aggregates. Important config: source set includes inline header-defined clock functions plus plugin and `VALUE_AT_MAX_TS`; deps include clock conversion and SQLite layers. Integration role: bundles timestamp conversion helpers into one plugin. Risk: header-defined function bodies increase compile coupling.
