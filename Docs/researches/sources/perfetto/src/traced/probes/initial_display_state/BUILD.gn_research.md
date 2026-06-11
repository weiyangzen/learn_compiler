# Research: sources/perfetto/src/traced/probes/initial_display_state/BUILD.gn

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/initial_display_state/BUILD.gn`
Purpose: GN build definition for the `android.polled_state` probe and its unit tests. The source set depends on tracing core, probe infrastructure, Android config/trace protos, and common probe helpers.

Important symbols/configuration: production sources are `initial_display_state_data_source.{cc,h}`; tests link generated C++ trace protos and tracing test support. Integration role: wires this probe into the Perfetto build graph as an optional traced probe component.
