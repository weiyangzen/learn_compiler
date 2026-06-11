# Research: sources/perfetto/src/tracing/test/mock_consumer.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/mock_consumer.cc`
High-level gMock-based consumer harness that turns async `TracingService::ConsumerEndpoint` callbacks into checkpoint-driven waits on `base::TestTaskRunner`. It covers connect/disconnect, tracing enable/disable, flush, readback decoding into `protos::gen::TracePacket`, stats, observable events, and attach/detach; risks are expectation ordering fragility and reliance on task-runner progress for destructor-time disconnect checks.
