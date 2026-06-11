# Research: sources/perfetto/src/traced/probes/ftrace/test/test_messages.proto

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/test/test_messages.proto`
Purpose: small proto schema used by tests that validate ftrace proto generation and field translation. `FakeFtraceEvent` mirrors a minimal ftrace envelope with common fields and a `oneof event`, while `FakeAllFieldsFtraceEvent` covers representative uint/pid/dev/inode/string field shapes.

Integration role: supports generator/parser tests where concrete field-number and type expectations matter. Study note: field ids `500+` on string fields likely exercise nontrivial proto mappings and ordering.
