# Research: sources/perfetto/src/tracing/internal/tracing_muxer_impl_integrationtest.cc

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/internal/tracing_muxer_impl_integrationtest.cc`
- Purpose: integration test validating trigger activation behavior across delayed producer connection in a real IPC service setup.
- Important symbols:
  - `TracingMuxerImplIntegrationTest`: fixture that skips Windows, manages environment-variable overrides, and resets `perfetto::Tracing` in teardown.
  - `TracingServiceThread`: starts a `ServiceIPCHost` on a dedicated `ThreadTaskRunner`, exposing producer and consumer socket paths.
  - `ActivateTriggers` test: sets a bad producer socket and valid consumer socket, initializes tracing, queues triggers before producer connection, then swaps socket files to allow producer reconnection and verifies emitted trigger data in the trace.
- Dependencies:
  - Real IPC host via `ServiceIPCHost`.
  - Temporary filesystem/socket setup via `TmpDirTree`.
  - Generated trace/trigger protos for validation.
  - `WaitableEvent` and blocking session APIs.
- Integration role:
  - Exercises the code path where `Tracing::ActivateTriggers()` stores pending triggers in `ProducerImpl::on_connect_triggers_` and later flushes them in `SendOnConnectTriggers()` after a reconnect.
  - Also indirectly validates consumer-only startup, later producer attachment, and end-to-end readback via `ReadTraceBlocking()`.
- Risks:
  - Test relies on filesystem rename choreography and Unix-socket semantics; it is intentionally skipped on Windows.
  - Environment-variable mutation is global and must be restored carefully, which the fixture does via a stack of previous values.
- Study notes:
  - This test is the best visible evidence for the deferred-trigger behavior in `tracing_muxer_impl.cc`.
  - When studying reconnection logic, match this test against `ActivateTriggers`, `ProducerImpl::OnConnect`, and `SendOnConnectTriggers()`.
