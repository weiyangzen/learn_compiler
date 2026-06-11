# Research: sources/perfetto/protos/perfetto/trace/android/typedef.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/typedef.proto`
Purpose: custom field option for attaching Android IntDef/typedef names. Key symbols: extension `google.protobuf.FieldOptions.typedef = 60001`. Dependencies: imports protobuf descriptors. Integration role: documentation/descriptor metadata that downstream tooling can use to map raw ints to symbolic Android constant domains. Risks/study: this is metadata only; wire values remain unconstrained integers.
