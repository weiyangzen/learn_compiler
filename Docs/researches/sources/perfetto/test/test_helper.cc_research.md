# Research: sources/perfetto/test/test_helper.cc

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/test_helper.cc`
- Purpose: implementation of a reusable integration-test harness for starting the service, connecting fake producers/consumers, issuing tracing commands, and synchronizing via task-runner checkpoints.
- Important symbols: `ProducerSocketForMode`, `ConsumerSocketForMode`, `TestHelper::ConnectConsumer`, `StartTracing`, `WaitForDataSourceConnected`, `QueryServiceStateAndWait`, `ReadTraceData`. It filters `full_trace_` into `trace_` by skipping metadata/system packets.
- Dependencies/integration: built on `ConsumerIPCClient`, `ServiceThread`, `FakeProducerThread`, `TestTaskRunner`, generated `TracePacket` and `TracingServiceState`.
- Risks/study notes: callbacks are moved and often nulled after one use, so reuse patterns matter. `WaitFor` uses polling every 0.5s rather than event-driven synchronization for some service-state checks.
