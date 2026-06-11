# Research: sources/perfetto/src/protozero/filtering/message_filter_unittest.cc

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/message_filter_unittest.cc`
- Purpose: comprehensive end-to-end tests for runtime filtering, including schema-derived bytecode, passthrough behavior, root rebasing, malformed inputs, real-trace pass-through, and semantic-type version handling.
- Important scenarios: `EndToEnd` field stripping on synthetic schemas; `Passthrough` preserves unknown inner fields when whole submessage is passed through; `ChangeRoot` rebases filter start; malformed messages enter error state but do not poison later valid calls; `RealTracePassthrough` compares parsed/serialized traces for semantic equality.
- Dependencies: many Perfetto protobuf/message helpers, temp files, descriptor blob, `FilterUtil`, parser/generator, `MessageFilter`.
- Integration role: validates the whole stack from schema annotations to bytecode to runtime rewrite behavior on realistic traces.
- Risks: pass-through equality test uses protobuf parse/serialize equivalence, not bytewise equality, which is appropriate because filtering normalizes some encodings; large embedded trace/filter constants make this file a major regression oracle but harder to audit manually.
- Study notes: semantic-type tests show that v2 base bytecode may deny fields while overlay-enabled load restores typed string filtering.
