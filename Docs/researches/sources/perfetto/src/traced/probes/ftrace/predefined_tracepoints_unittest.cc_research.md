# Research: sources/perfetto/src/traced/probes/ftrace/predefined_tracepoints_unittest.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/predefined_tracepoints_unittest.cc`
Purpose: verifies accessibility filtering behavior under both per-event `enable` probing and generic `set_event` probing. The tests use mocked `Tracefs` and `ProtoTranslationTable` to show that only readable/writable events survive and empty categories are dropped.

Important coverage: `gfx` is populated from `GetEventsByGroup("mdss")`, while `freq` exercises hardcoded events. Study note: these tests validate the filter layer only, not the correctness or completeness of the hardcoded category catalogs.
