# Research: sources/perfetto/protos/perfetto/trace/android/view/insetssourceconsumer.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/insetssourceconsumer.proto`
Purpose: client-side consumer state for an inset source. Key symbols: focus/request visibility, `InsetsSourceControlProto`, pending frames, animation state, `type_number`, deprecated string type. Dependencies: imports source control and rect protos. Integration role: generic base used directly and via IME-specific wrapper. Risks/study: numeric animation state/type fields are untyped raw ints.
