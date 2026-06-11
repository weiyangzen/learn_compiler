# Research: sources/perfetto/protos/perfetto/trace/android/server/inputmethod/inputmethodmanagerservice.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/server/inputmethod/inputmethodmanagerservice.proto`
Purpose: state dump of `InputMethodManagerService`. Key symbols: current method/client/window IDs, many booleans, embedded `EditorInfoProto`, and reserved deprecated field 9. Dependencies: imports editor info proto. Integration role: server-side IME state payload for Winscope trace files. Risks/study: many identity fields are plain strings with implied object formatting; field reservations preserve wire compatibility.
