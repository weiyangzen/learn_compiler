# Research: sources/perfetto/src/tracing/service/packet_stream_validator_unittest.cc

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/service/packet_stream_validator_unittest.cc`
- Purpose: functional tests for accepted/rejected packet streams.
- Important symbols/tests: validates empty/simple/complex packets, fragmentation handling, truncation/trailing garbage detection, and rejection of reserved fields like `trusted_uid`, `trusted_pid`, `machine_id`, `service_event`, `trace_provenance`, and `protovms`.
- Dependencies/integration: uses generated `protos::gen::TracePacket` and related trace/ftrace/perfetto message types.
- Risks/study notes: tests confirm rejection even when reserved fields are zero-valued, which matters for security because presence alone is prohibited.
