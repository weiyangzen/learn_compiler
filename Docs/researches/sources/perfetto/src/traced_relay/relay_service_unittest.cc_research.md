# Research: sources/perfetto/src/traced_relay/relay_service_unittest.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced_relay/relay_service_unittest.cc`
- Purpose: unit-tests relay service socket pairing, injected `SetPeerIdentity`, machine-ID hint stability, and relay-client error handling.
- Important symbols: `TestEventListener`; tests `SetPeerIdentity`, `MachineIDHint`, `OnErrorCallback`, relay-client standalone identity send.
- Dependencies: `UnixSocket`, IPC frame deserializer, `TestTaskRunner`, gMock.
- Integration role: verifies pre-queued identity injection before producer payload, and exercises reconnect/error paths without full traced service.
- Risks surfaced: tests are disabled on macOS/Windows because abstract sockets/pseudo boot ID support differ; pseudo boot ID expectations are platform-conditional even within supported OSes.
