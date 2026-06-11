# Research: sources/perfetto/protos/perfetto/trace/android/network_trace.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/network_trace.proto`
Purpose: network packet tracing with optional interning and aggregation. Key symbols: `TrafficDirection`, `NetworkPacketEvent`, `NetworkPacketBundle` with `iid` or inline `ctx`, and `NetworkPacketContext`. Dependencies: self-contained. Integration role: supports both raw-ish per-packet bundles and interned context reuse. Risks/study: bundle fields can represent exact packets or aggregated summaries depending on `total_packets`/`total_duration`; `length` in `NetworkPacketEvent` is ignored when the message is used as bundle context.
