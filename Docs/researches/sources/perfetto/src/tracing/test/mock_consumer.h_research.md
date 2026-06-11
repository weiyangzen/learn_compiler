# Research: sources/perfetto/src/tracing/test/mock_consumer.h

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/mock_consumer.h`
Consumer test double API wrapping the real `Consumer` interface with convenience waits and gMock hooks. The notable design detail is the pointer-based `OnTraceData` mock workaround for move-only packet vectors; this file is the reusable consumer harness for service/integration tests.
