# Research: sources/perfetto/protos/perfetto/trace/android/bluetooth_trace.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/bluetooth_trace.proto`
Purpose: aggregated Bluetooth HCI traffic stats. Key symbols: `BluetoothTracePacketType` and `BluetoothTraceEvent` with counts, lengths, interval duration, and optional command/event breakdown fields. Dependencies: self-contained. Integration role: compact periodic telemetry rather than raw packet dumps. Risks/study: `duration` is `uint32` despite nanosecond comment; payload is summary-level and packet-type-specific fields are only meaningful for some enum values.
