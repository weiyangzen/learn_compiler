# Research: sources/perfetto/include/perfetto/public/protos/trace/test_event.pzc.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/protos/trace/test_event.pzc.h`
- Purpose: generated test schema used to exercise general serialization, nesting, repeated fields, debug annotations, and ProtoVM patch/incremental-state behavior.
- Key symbols: `TestEvent`, nested `ProtoVmIncrementalState`, `ProtoVmPatch`, `ProtoVmMessage`, `ProtoVmSubmessage`, `TestPayload`; fields cover scalars, repeated ints, nested messages, delete lists, and debug annotations.
- Dependencies/integration: useful schema for tests/utilities around public protobuf writing and ProtoVM patch semantics.
- Risks/study notes: visible field layout shows intended merge/delete patterns for ProtoVM-related testing; repeated ints are non-packed here because declared as `VARINT` repeated field entries.
