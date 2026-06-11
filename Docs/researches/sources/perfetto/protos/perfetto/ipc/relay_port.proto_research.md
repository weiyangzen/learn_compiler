# Research: sources/perfetto/protos/perfetto/ipc/relay_port.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/ipc/relay_port.proto`
Defines a narrow relay-service RPC surface for multi-machine tracing: `InitRelay` and two-phase `SyncClock`. It imports `common/system_info.proto` and carries remote `SystemInfo` plus clock snapshots keyed by builtin clock IDs. Integration role is remote/guest stitching into host traces; the main study point is the phase-based clock sync protocol and its dependence on repeated round trips for accuracy.
