# Research: sources/perfetto/protos/perfetto/trace/etw/etw_event.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/etw/etw_event.proto`
Purpose: generic ETW event envelope. Key symbols: `EtwTraceEvent` with common `timestamp`, `cpu`, `thread_id`, and `oneof event` for all imported ETW payload types. Dependencies: imports `etw.proto`. Integration role: per-event transport unit inside ETW bundles. Risks/study: event type discrimination depends entirely on the `oneof`; timestamp unit is not restated here.
