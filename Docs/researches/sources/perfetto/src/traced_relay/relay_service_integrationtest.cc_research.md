# Research: sources/perfetto/src/traced_relay/relay_service_integrationtest.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced_relay/relay_service_integrationtest.cc`
- Purpose: end-to-end validation of relayed producer traffic, multi-relay machine ID assignment, and relay-client clock sync/system-info emission.
- Important scenarios: `BasicCase`, `MachineID_MultiRelayService`, `RelayClient`; uses `TestHelper`, `FakeProducerThread`, `TraceConfig::set_trace_all_machines(true)`.
- Dependencies: daemon-starting test harness, generated trace/test config protos, remote clock sync proto.
- Integration role: proves actual traced/traced_relay interoperability instead of just unit behavior.
- Risks surfaced: machine ID ordering across multiple relay services is nondeterministic; tests rely on available local TCP ports and event-loop checkpoints.
