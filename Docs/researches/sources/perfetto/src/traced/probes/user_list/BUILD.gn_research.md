# Research: sources/perfetto/src/traced/probes/user_list/BUILD.gn

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced/probes/user_list/BUILD.gn`
- Purpose: GN target definition for the Android user-list probe and its unit tests.
- Important configuration: `source_set("user_list")` builds `user_list_data_source.{cc,h}`; `perfetto_unittest_source_set("unittests")` builds `user_list_unittest.cc`.
- Dependencies: tracing core, probe `data_source`, Android config/trace protos (`zero`/`cpp`), base utilities, traced extension headers.
- Integration role: wires this probe into the traced probes build graph; test target uses pbzero and generated decode-side protos.
- Risks: Android-specific proto deps make portability constrained; no visible platform guards here, so higher-level build logic likely decides inclusion.
