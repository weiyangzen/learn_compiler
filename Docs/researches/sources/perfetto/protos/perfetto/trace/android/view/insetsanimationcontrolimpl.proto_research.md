# Research: sources/perfetto/protos/perfetto/trace/android/view/insetsanimationcontrolimpl.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/insetsanimationcontrolimpl.proto`
Purpose: state dump of `InsetsAnimationControlImpl`. Key symbols: cancelled/finished state, pending/current alpha/fraction, matrix/insets as strings, `shown_on_finish`. Dependencies: self-contained. Integration role: nested under `InsetsControllerProto`. Risks/study: several complex values are stringified rather than structured, limiting machine interpretation.
