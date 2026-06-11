# Research: sources/perfetto/protos/perfetto/proto_filtering/proto_filter_options.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/proto_filtering/proto_filter_options.proto`
Purpose: defines field-level protobuf options to drive semantic/opaque filtering behavior. Key symbols: `ProtoFilterOptions` (`semantic_type`, `filter_string`, `passthrough`, `allow_v2_with_semantic_type`, `allow_v1_with_filter_string`) and `extend google.protobuf.FieldOptions { optional ProtoFilterOptions proto_filter = 73400001; }`. Dependencies/integration: imports `google/protobuf/descriptor.proto` and `protos/perfetto/common/semantic_type.proto`; intended to replace some command-line filtering configuration with schema annotations. Risks/study notes: semantics depend on external filter bytecode versions (`v1`, `v2`, `v54 overlay`) named only in comments, and most constraints are type/field-kind conventions rather than enforced rules.
