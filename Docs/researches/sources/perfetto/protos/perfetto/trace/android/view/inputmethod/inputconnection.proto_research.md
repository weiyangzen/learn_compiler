# Research: sources/perfetto/protos/perfetto/trace/android/view/inputmethod/inputconnection.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/inputmethod/inputconnection.proto`
Purpose: snapshot of `InputConnection` state plus structured method-call tracing. Key symbols: `InputConnectionProto`, `InputConnectionCallProto` `oneof` for getter calls, nested request/result messages, and reserved fields where actual text content was omitted. Dependencies: self-contained. Integration role: captures IME/editor interaction without persisting actual text payloads. Risks/study: privacy-driven reservations mean semantics are mostly around offsets/flags, not content; only one method call can be represented per wrapper.
