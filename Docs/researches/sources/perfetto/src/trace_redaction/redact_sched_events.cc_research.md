# Research: sources/perfetto/src/trace_redaction/redact_sched_events.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/redact_sched_events.cc`
- Purpose: rewrites scheduling-related ftrace data, handling both normal `event` messages and packed `compact_sched` encoding.
- Key pieces: `InternTable` deduplicates/extends compact-sched comm strings in a fixed backing array; `Transform` validates `timeline`, `package_uid`, `modifier_`, `waking_filter_`; `OnFtraceEventSwitch` always preserves switch events but may rewrite `prev/next_pid` and `prev/next_comm`; `OnFtraceEventWaking` may drop waking payloads entirely based on wakee pid filter.
- Compact sched logic: `OnCompSchedSwitch` rewrites packed `switch_next_pid` and `switch_next_comm_index` while passing through untouched packed fields as opaque blobs; `OnCompactSchedWaking` filters associative-array rows and repairs delta timestamps via a bucket so dropped rows do not distort downstream absolute times.
- Dependencies/integration: depends on `protozero::PackedVarInt`, pbzero sched protos, `PidCommModifier`, `PidFilter`, and shared `proto_util`. Used twice in the redaction pipeline: first for comm clearing, later for thread merging pid rewrites.
- Risks/study notes: `InternTable` has a fixed `4096 * 16` char budget and returns `-1` on overflow; compact-sched parsing is strict about parallel packed-array lengths; waking only considers wakee pid, leaving outer waker pid untouched for separate transforms.
