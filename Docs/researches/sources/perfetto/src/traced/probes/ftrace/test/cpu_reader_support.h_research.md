# Research: sources/perfetto/src/traced/probes/ftrace/test/cpu_reader_support.h

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/test/cpu_reader_support.h`
Purpose: declares shared test helpers and the `ExamplePage` fixture descriptor. Integration role: consumed by CPU reader/ftrace parser tests to avoid rebuilding translation tables and to materialize raw page buffers from text fixtures.

Study note: `ExamplePage` is only metadata; the interesting behavior lives in the `.cc` helpers.
