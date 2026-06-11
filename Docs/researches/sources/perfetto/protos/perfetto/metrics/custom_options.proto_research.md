# Research: sources/perfetto/protos/perfetto/metrics/custom_options.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/custom_options.proto`
Purpose: defines custom field options used by metric protos, mainly for JSON/export metadata. Key symbols: `extend google.protobuf.FieldOptions` with `unit = 50001` and `improvementDirection = 50002`. Dependencies/integration: imported by several Chrome metric protos; depends on `google/protobuf/descriptor.proto`. Risks/study notes: option values are untyped strings, so correctness is convention-based and tooling must tolerate unknown or inconsistent spellings.
