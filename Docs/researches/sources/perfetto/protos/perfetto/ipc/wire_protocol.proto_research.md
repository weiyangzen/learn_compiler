# Research: sources/perfetto/protos/perfetto/ipc/wire_protocol.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/ipc/wire_protocol.proto`
Low-level transport frame schema for Perfetto IPC, centered on `IPCFrame` and nested bind/invoke/reply/error/peer-identity messages. It is generator-facing binary tooling rather than end-user config, encoding request IDs, service/method IDs, raw proto payloads, streaming reply state, and special peer identity bootstrapping for relayed connections. Risks are pure protocol compatibility: field numbers and oneof layout are effectively frozen, and comments document security-sensitive behavior around AF_UNIX vs AF_VSOCK/INET identity.
