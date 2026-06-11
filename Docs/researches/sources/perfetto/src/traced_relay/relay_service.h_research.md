# Research: sources/perfetto/src/traced_relay/relay_service.h

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced_relay/relay_service.h`
- Purpose: declares relay-side control/client classes and public testing hooks.
- Important symbols: `RelayClient` with `Phase { CONNECTING, PING, UPDATE }`; `RelayService::PendingConnection`; `GetMachineIdHint`; testing setters for disabling relay client or overriding machine ID hint.
- Dependencies: `UnixSocket`, tracing service forward decls, `SocketRelayHandler`, `RelayIPCClient`.
- Integration role: clean split between control-plane relay connection (`RelayClient`) and data-plane socket forwarding (`SocketRelayHandler` managed by `RelayService`).
- Risks: header exposes several testing-only knobs, which signal internal complexity around timing and identity generation.
