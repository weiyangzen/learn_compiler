# Research: sources/perfetto/src/traced/probes/statsd_client/statsd_binder_data_source.cc

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/statsd_client/statsd_binder_data_source.cc`
Implements `android.statsd`, bridging statsd binder callbacks into trace packets. Core pieces are lazy-loaded subscription APIs, `SubscriptionTracker` (mutex-protected singleton mapping subscription IDs to task runners/weak pointers), `Start`, `OnData`, and flush handling via `pending_flush_callback_`; received `ShellData` payload bytes are appended directly into `TracePacket.statsd_atom`. Dependencies are Android internal statsd hooks, binder-thread/task-runner handoff, weak pointers, and statsd/pbzero shell-data formats; risks/study notes: thread-safety and lifetime correctness hinge on `SubscriptionTracker`, only one flush callback is retained at a time, and payload passthrough assumes `ShellData.atom` wire format exactly matches `TracePacket.statsd_atom`.
