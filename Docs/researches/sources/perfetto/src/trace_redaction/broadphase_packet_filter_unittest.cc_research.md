# Research: sources/perfetto/src/trace_redaction/broadphase_packet_filter_unittest.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/broadphase_packet_filter_unittest.cc`
- Purpose: unit-tests packet-mask and ftrace-mask behavior, including error cases and specific keep/drop semantics.
- Important symbols: tests for empty masks, null/empty packet, packet timestamp retention, bundle retention, event-level retention/drop.
- Dependencies: generated `gen` protobuf classes for easy construction, status matchers, pbzero field-number constants.
- Integration role: locks down contract that packet mask gates top-level traversal and ftrace mask gates per-event payload copying.
- Risks/study notes: tests reveal intentional semantics: keeping `kFtraceEvents` preserves bundle structure even if event payloads become empty.
