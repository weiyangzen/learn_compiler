# Research: sources/perfetto/protos/perfetto/trace/android/privacy.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/privacy.proto`
Purpose: custom privacy annotation extensions for fields/messages. Key symbols: `Destination`, `PrivacyFlags`, and extensions of `google.protobuf.FieldOptions`/`MessageOptions`. Dependencies: imports `google/protobuf/descriptor.proto`. Integration role: policy metadata used by producers/tools to classify exportability and regex redaction needs. Risks/study: annotations do not enforce behavior by themselves; `DEST_UNSET` is semantically treated as explicit per comments.
