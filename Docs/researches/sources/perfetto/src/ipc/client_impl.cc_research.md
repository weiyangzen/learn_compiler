# Research: sources/perfetto/src/ipc/client_impl.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/ipc/client_impl.cc`
- Purpose: client-side IPC implementation on top of `UnixSocket`, handling service binding, method invocation, reconnection, frame decode/encode, FD passing, and reply dispatch.
- Important symbols/config: `TryConnect`, `BindService`, `BeginInvoke`, `SendFrame`, `OnConnect`, `OnDisconnect`, `OnDataAvailable`, `OnFrameReceived`, `OnBindServiceReply`, `OnInvokeMethodReply`; `queued_requests_` tracks outstanding bind/invoke operations by request id.
- Dependencies/integration: uses `ServiceProxy`, `TaskRunner`, `UnixSocket`, `BufferedFrameDeserializer`, weak pointers, and generated wire protocol. Reconnection optionally combines delayed backoff with `WatchUnixSocketCreation`.
- Risks/study notes: send path is explicitly blocking, so caller backpressure is unresolved. Lifetime correctness depends on weak pointers and `invoking_method_reply_` guard. Disconnect handling rejects queued binds/invokes asynchronously through service proxies.
