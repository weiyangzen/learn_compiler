# Research: sources/perfetto/protos/perfetto/trace/chrome/chrome_trace_packet.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/chrome/chrome_trace_packet.proto`
Purpose: minimal `TracePacket` subset for Chrome, using proto3 for unknown-field dropping speed. Key symbols: `ChromeTracePacket` fields mirror selected `TracePacket` IDs, including `chrome_events`, `clock_snapshot`, `track_event`, descriptors, config/stats, interned data, and incremental-state flags. Dependencies: imports common trace stats/config plus clock, interned_data, profiling, and track_event protos. Integration role: avoids dragging the full Perfetto trace schema into Chrome binaries while preserving field-number compatibility. Risks/study: field IDs must stay in sync with real `TracePacket`; proto3 choice is an intentional ABI/perf tradeoff around unknown field retention.
