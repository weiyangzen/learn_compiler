# Research: sources/perfetto/protos/perfetto/trace/trace_packet.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/trace_packet.proto`
Purpose: the core schema of Perfetto traces, defining packet timestamping, sequencing, incremental-state rules, and the huge union of payload types. Important symbols: `TracePacket`, nested `ProtoVms`, `timestamp`, `timestamp_clock_id`, `oneof data`, trusted metadata fields, `interned_data`, `SequenceFlags`, `trace_packet_defaults`, `previous_packet_dropped`, `first_packet_on_sequence`, `machine_id`. Dependencies: imports nearly every trace-domain schema shown here and many others. Integration role: every trace producer/consumer centers on this message. Risks/study: this is the highest-coupling ABI surface; field numbers, sequence semantics, incremental-state resets, and stable-vs-unstable API comments matter more than any single payload field.
