# Research: sources/perfetto/src/trace_redaction/boardphase_packet_filter_integrationtest.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/boardphase_packet_filter_integrationtest.cc`
- Purpose: end-to-end check that the broad-phase packet filter keeps only allowlisted top-level packet fields and ftrace subfields.
- Important symbols: `BroadphasePacketFilterIntegrationTest`, `ScanPacketFields`, `ScanFtraceEventFields`.
- Dependencies: `PopulateAllowlists`, `BroadphasePacketFilter`, integration fixture, `Trace`/`TracePacket` pbzero decoders.
- Integration role: verifies interaction between build-stage allowlist population and transform-stage packet pruning.
- Risks/study notes: filename typo (`boardphase`) differs from class/type spelling (`Broadphase`); test is mask-based and intentionally non-fragile, so it checks inclusion/exclusion classes rather than exact packet shape.
