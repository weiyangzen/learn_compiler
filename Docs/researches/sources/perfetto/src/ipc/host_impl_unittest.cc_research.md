# Research: sources/perfetto/src/ipc/host_impl_unittest.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/ipc/host_impl_unittest.cc`
Purpose: server-side unit/integration tests for `HostImpl` behavior across bind/invoke/reply/disconnect/FD/identity flows. It builds a fake service and fake client on real or test sockets.

Important symbols: `FakeService` exposes one descriptor-defined method with a mock `OnFakeMethod1`; `FakeClient` serializes/receives raw `Frame`s and tracks request IDs; `HostImplTest` provisions either normal socket-based or Fuchsia adopted-socket setup. Coverage includes failed/successful bind, nonexistent method rejection, normal reply, `drop_reply`, FD send/receive, disconnect-before-reply, async moved `DeferredBase`, and `ClientInfo`/`SetPeerIdentity` on Unix vs TCP.

Dependencies: `TestTaskRunner`, `TestSocket`, generated test protos, GMock, `BufferedFrameDeserializer`. Integration role: regression net for host transport and service-dispatch contract. Risks/study notes: tests assume reply correlation via monotonically increasing request IDs and one terminal reply unless `has_more`; there are TODO gaps for many-clients/out-of-order/streaming/leak scenarios.
