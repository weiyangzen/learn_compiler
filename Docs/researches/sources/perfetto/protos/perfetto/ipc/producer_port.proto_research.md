# Research: sources/perfetto/protos/perfetto/ipc/producer_port.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/ipc/producer_port.proto`
Defines the producer-side RPC contract for connection initialization, data source registration, chunk commits, async commands, trigger activation, synchronization, and descriptor updates. It depends on commit-data, data-source config, and data-source descriptor protos, and its nested async command messages (`SetupTracing`, `SetupDataSource`, `StartDataSource`, `Flush`, `ClearIncrementalState`) model the service-to-producer state machine. Risks are high because this is performance- and ABI-critical: shared-memory negotiation, producer-provided SMBs, async ordering, and backward compatibility with older Android releases all matter.
