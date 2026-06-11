# Research: sources/perfetto/protos/perfetto/trace/android/view/imeinsetssourceconsumer.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/imeinsetssourceconsumer.proto`
Purpose: IME-specific extension of generic insets source consumer state. Key symbols: nested `InsetsSourceConsumerProto`, reserved field 2, pending/hide/show request booleans. Dependencies: imports `insetssourceconsumer.proto`. Integration role: part of client-side IME tracing. Risks/study: some animation-state booleans are deprecated, so consumers should prefer `has_pending_request` and generic source consumer state.
