# Research: sources/perfetto/protos/perfetto/trace/etw/etw_event_bundle.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/etw/etw_event_bundle.proto`
Purpose: bundles ETW events by CPU. Key symbols: `EtwTraceEventBundle {cpu, repeated event}`. Dependencies: imports `etw_event.proto`. Integration role: reflects ETW per-processor buffering and provides a batching container. Risks/study: comments imply events in a bundle are already synchronized per CPU buffer, but cross-CPU ordering still needs timestamp handling.
