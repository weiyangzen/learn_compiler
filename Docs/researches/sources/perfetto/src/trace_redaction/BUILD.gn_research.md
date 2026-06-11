# Research: sources/perfetto/src/trace_redaction/BUILD.gn

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/BUILD.gn`
- Purpose: declares build graph for the trace redaction library, CLI, unit tests, and integration tests.
- Important symbols/config: `executable("trace_redactor")`, `source_set("trace_redaction")`, conditional `integrationtests`, `perfetto_unittest_source_set("unittests")`, `enable_perfetto_integration_tests`.
- Dependencies: protozero, trace processor util targets, many Perfetto trace proto targets, base/test support.
- Integration role: makes `trace_redaction` a reusable library and `trace_redactor` the external entrypoint; wires generated protobuf targets needed by packet-level transforms.
- Risks/study notes: source lists show the subsystem surface area; integration tests depend on full trace processor and non-minimal protos, so this target is heavier than the library.
