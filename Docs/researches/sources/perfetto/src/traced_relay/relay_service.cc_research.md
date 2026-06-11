# Research: sources/perfetto/src/traced_relay/relay_service.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced_relay/relay_service.cc`
- Purpose: implements both the global `RelayClient` used for host connection/time sync and `RelayService`, which accepts local producer connections and forwards them to remote traced instances.
- Important symbols: `GenerateSetPeerIdentityRequest`; `SetSystemInfo`; `RelayClient::{Connect,OnConnect,OnServiceConnected,SendSyncClockRequest,OnSyncClockResponse}`; `RelayService::{Start,OnNewIncomingConnection,OnConnect,ReconnectRelayClient,GetMachineIdHint}`; `RelayServiceMain`.
- Dependencies: `UnixSocket`, `RelayIPCClient`, buffered IPC frame serialization, clock snapshot capture, system-info helpers, default socket env/config, watchdog, platform-specific `statx`/`uname`/QNX APIs.
- Integration role: enables multi-machine tracing by proxying producer traffic and maintaining separate relay control traffic for machine identity and remote clock synchronization.
- Risks: connection lifecycle is complex and split across two abstractions; pending connections buffer a forged `SetPeerIdentity` frame before remote connect succeeds; pseudo boot ID generation is platform-specific and may legitimately return empty; retry backoff is stateful and depends on whether IPC ever connected.
- Study notes: `RelayClient` runs a PING then UPDATE sync-clock cycle and reschedules every 30s. `RelayServiceMain` requires `GetRelaySocket()` to be non-empty and can bind via Android init-provided socket FD.
