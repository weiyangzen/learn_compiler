# Research: sources/perfetto/protos/perfetto/trace/android/inputmethodservice/inputmethodservice.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/inputmethodservice/inputmethodservice.proto`
Purpose: state dump of `InputMethodService`. Key symbols: many booleans/strings, nested `InsetsProto`, reserved field numbers 16 and 17, and embedded `EditorInfoProto`/`InputConnectionCallProto`. Dependencies: imports soft input window and inputmethod view protos. Integration role: payload inside IME trace files. Risks/study: many textual fields are stringified object dumps rather than structured submessages; reserved fields indicate schema evolution constraints.
