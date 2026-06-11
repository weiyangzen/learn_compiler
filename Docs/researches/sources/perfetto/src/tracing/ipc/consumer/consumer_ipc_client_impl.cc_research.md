# Research: sources/perfetto/src/tracing/ipc/consumer/consumer_ipc_client_impl.cc

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/ipc/consumer/consumer_ipc_client_impl.cc`
- Purpose: IPC-backed implementation of `TracingService::ConsumerEndpoint`.
- Important symbols:
  - `ConsumerIPCClient::Connect(...)`: factory returning `ConsumerIPCClientImpl`.
  - Constructor: creates `ipc::Client`, binds `ConsumerPortProxy`, and stores raw `Consumer*`.
  - `OnConnect` / `OnDisconnect`: transport events forwarded to the higher-level `Consumer`.
  - Request methods: `EnableTracing`, `ChangeTraceConfig`, `StartTracing`, `DisableTracing`, `ReadBuffers`, `FreeBuffers`, `Flush`, `Detach`, `Attach`, `GetTraceStats`, `ObserveEvents`, `QueryServiceState`, `QueryCapabilities`, `SaveTraceForBugreport`, `CloneSession`.
  - Response handlers:
    - `OnReadBuffersResponse`: reconstructs `TracePacket`s from chunked slice payloads using `partial_packet_`.
    - `OnEnableTracingResponse`: converts IPC failure or disabled response into `Consumer::OnTracingDisabled`.
    - `OnQueryServiceStateResponse`: merges multi-part `TracingServiceState` protobuf payloads by concatenating serialized fragments and parsing once at end.
- Dependencies:
  - IPC client/proxy layer, core consumer interface, observable events, trace stats/state/config, weak-pointer utilities, generated IPC protos.
- Integration role:
  - This is the remote-service transport used by `TracingMuxerImpl::ConsumerImpl` through the `ConsumerEndpoint` interface.
  - Supports older-service compatibility in a few places by treating missing IPC support as feature absence rather than hard failure (`QueryCapabilities`, `SaveTraceForBugreport`, `CloneSession`).
- Risks:
  - Lifetime is delicate: code relies on destroying the endpoint before the underlying `Consumer*`; comments explicitly call this out.
  - `QueryServiceState` merging assumes concatenated serialized partial messages can be reparsed into one valid proto; that is a protocol contract, not generic protobuf behavior.
  - Windows rejects FD-based output paths for `EnableTracing` and `CloneSession`.
- Study notes:
  - Compare methods here to the muxer’s `ConsumerImpl` methods; the muxer adds session state/pending-operation handling, while this file does wire transport only.
  - `ReadBuffers` and `ObserveEvents` are the main streaming-style paths; most other methods are one-shot RPCs.
