# Research: sources/perfetto/src/ipc/host_impl.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/ipc/host_impl.cc`
Purpose: concrete IPC host/server implementation handling socket accept, frame parsing, service exposure, method dispatch, peer identity propagation, and reply emission. It is the central server-side runtime behind `Host::CreateInstance`.

Important symbols/configuration: `kHostSockFamily` chooses TCP vs Unix based on `kUseTCPSocket`; `GenerateMachineID` hashes remote host identity for non-local clients; `ClientConnection` exposes `GetPosixPeerUid()` / `GetLinuxPeerPid()`. `OnReceivedFrame` dispatches `BindService`, `InvokeMethod`, and `SetPeerIdentity`; `OnInvokeMethod` decodes request protobufs via `ServiceDescriptor`, binds a `Deferred<ProtoMessage>` unless `drop_reply`, sets `service->client_info_` and `received_fd_`, then invokes the service method. `ReplyToMethodInvocation` serializes replies into wire `Frame`s, preserving `has_more` and optional FD transfer.

Dependencies: `base::UnixSocket`, `TaskRunner`, crash keys, `Service`, `ServiceDescriptor`, `BufferedFrameDeserializer`, generated `wire_protocol.gen.h`. Integration role: glue between transport framing and service descriptor-driven dispatch. Risks/study notes: request decoding failures silently return unsuccessful replies; peer identity overrides are trusted for non-Unix sockets once `SetPeerIdentity` arrives; send timeout shutdown semantics are relied on to avoid hangs; `received_fd_` is single-slot and DCHECKed, so concurrent/malformed extra FDs are not tolerated.
