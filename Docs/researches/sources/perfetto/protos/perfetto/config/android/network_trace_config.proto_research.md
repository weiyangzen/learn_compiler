# Research: sources/perfetto/protos/perfetto/config/android/network_trace_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/android/network_trace_config.proto`
Defines `NetworkPacketTraceConfig` for `android.network_packets`. Important fields are `poll_ms`, `aggregation_threshold`, `intern_limit`, and drop flags for `local_port`, `remote_port`, and `tcp_flags`; comments explain the per-packet vs aggregate transition and interning fallback behavior. Integration role is balancing fidelity, normalization quality, and ring-buffer pressure for packet tracing. Risks are trace loss from undersized polling, loss of diagnostics from dropped fields, and ambiguity from aggregate-only recording at low thresholds.
