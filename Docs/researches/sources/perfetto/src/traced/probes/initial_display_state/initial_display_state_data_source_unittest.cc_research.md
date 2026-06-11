# Research: sources/perfetto/src/traced/probes/initial_display_state/initial_display_state_data_source_unittest.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/initial_display_state/initial_display_state_data_source_unittest.cc`
Purpose: validates successful property capture, partial parse failure, and full read failure. The tests override `ReadProperty` and inspect `TraceWriterForTesting` output packets.

Important coverage: confirms invalid brightness strings are simply omitted while valid display-state integers still serialize, and that no `initial_display_state` submessage is emitted if both reads fail. Study note: this locks in the datasource’s permissive partial-population behavior.
