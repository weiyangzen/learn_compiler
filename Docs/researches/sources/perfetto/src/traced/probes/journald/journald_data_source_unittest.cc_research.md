# Research: sources/perfetto/src/traced/probes/journald/journald_data_source_unittest.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/journald/journald_data_source_unittest.cc`
Purpose: lightweight constructor/descriptor/flush safety tests for the journald datasource. The tests mainly assert “does not crash” properties when no journal is started or only config parsing occurs.

Important coverage: default stats are zero, `Flush` before `Start` still invokes the callback, config raw parsing accepts min-priority and filter lists, and the static descriptor name is correct. Study note: behavior under live journal input is not unit-tested here.
